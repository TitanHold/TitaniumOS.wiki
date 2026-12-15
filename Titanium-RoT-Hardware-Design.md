# Titanium RoT Hardware Design

> [!NOTE]
> Part of the planned **[Titanium RoT](Titanium-RoT)** hardware companion (`TitanHold/titanium-rot`). Website reference: [titaniumos.org/rot#hardware-spec](https://titaniumos.org/rot#hardware-spec).

This page consolidates the Prototype Bill of Materials (BoM), conflict-free **STM32H723ZGT6** (LQFP-144) pin allocation, electrical schematics for the SPI bus multiplexer and level shifters, open-drain reset gate, dual-header discrete TPM 2.0 pinouts, and USB HSM power switch wiring.

---

## 1. Prototype Bill of Materials (BoM)

| Subsystem | Component / Part Number | Key Specs & Role | Est. Unit Cost (USD) |
| :--- | :--- | :--- | :--- |
| **Bridge Compute** | **STMicroelectronics `STM32H723ZGT6`** *(or `Nucleo-H723ZG`)* | Arm Cortex-M7 @ 550 MHz, dual USB controllers (Host + Device), 6x SPI, 10/100 Ethernet MAC, hardware SHA-256. | \$12.00 *(IC)* / \$28.00 *(Dev)* |
| **SPI Bus Multiplexer** | **Texas Instruments `TS3A27518E`** | 6-channel, 2:1 bidirectional high-speed analog/digital switch (100+ MHz); isolates PCH from SPI flash during boot. | \$1.10 |
| **SPI Level Shifter** | **Texas Instruments `SN74AVC4T774`** *(x2)* | 4-bit dual-supply directional translator (1.2V–3.6V) with `Ioff` partial-power-down isolation; supports 1.8V & 3.3V flash. | \$1.40 *(each)* |
| **Reset / Tamper Gate** | **ON Semi `BSS138`** (SOT-23) + **`SMAJ5.0A`** | Open-drain N-MOSFET asserting motherboard `RST#` to GND without back-powering; ESD TVS protection. | \$0.45 |
| **TPM 2.0 Sockets** | **2x6 (12-Pin) & 2x7 (14-1 Pin) 2.0mm Headers** | Supports either MSI (`MS-4462`) or ASUS (`TPM-SPI`) discrete SPI TPM 2.0 modules on a shared `SPI2` bus. | \$1.50 |
| **USB HSM Port** | **USB-A Receptacle + TI `TPS2051BDBVR`** | 500 mA current-limited power switch (`EN` + `OC#` fault reporting) allowing hard power-cycling of the USB HSM. | \$1.80 |
| **Host PC Interface** | **Internal 9-Pin IDC USB Header + USB-C** | Connects to legacy motherboard internal USB 2.0 header for Composite CCID + WinUSB/HID gadget interface. | \$1.20 |
| **SPI Flash Tap** | **Pomona `5250` SOIC-8 Test Clip** | Non-invasive clip-on interconnect for SOIC-8 BIOS flash chips (keep ribbon `< 10 cm`). | \$18.00 |
| **Power Regulation** | **TI `TPS63020` Buck-Boost + `TPS7A20` LDO** | Converts `5VSB` / PoE input to clean `3.3V_BRIDGE` rail (~30–60 mA standby draw). | \$4.50 |

---

## 2. Conflict-Free `STM32H723ZGT6` Pin Allocation (LQFP-144)

Routing all four hardware interfaces plus RMII Ethernet simultaneously requires avoiding collisions between `SPI2` and the `USB_OTG_HS` internal FS PHY (`PB14`/`PB15`):

| Subsystem / Bus | STM32 Peripheral | Conflict-Free Pin Assignments |
| :--- | :--- | :--- |
| **Motherboard SPI BIOS Tap** | `SPI1` + Control GPIOs | `PA5` (SCK), `PA6` (MISO), `PD7` (MOSI), `PA4` (CS#), `PE2` (MUX_SEL), `PE3` (LS_OE#), `PC0` (RST_HOLD) |
| **Discrete SPI TPM 2.0** | `SPI2` + Sideband | `PD3` (SCK), `PC2` (MISO), `PC3` (MOSI), `PB12` (CS#), `PD8` (TPM_RST#), `PD9` (TPM_PIRQ#) |
| **USB HSM Host Port** | `USB_OTG_FS` + Switch | `PA11` (DM), `PA12` (DP), `PD10` (HSM_PWR_EN), `PD11` (HSM_OC_FAULT#) |
| **Legacy Host Gadget Port** | `USB_OTG_HS` (FS Internal PHY) | `PB14` (DM), `PB15` (DP) |
| **Out-of-Band Ethernet** | `ETH` (RMII) | `PA1` (REF_CLK), `PA2` (MDIO), `PA7` (CRS_DV), `PC1` (MDC), `PC4` (RXD0), `PC5` (RXD1), `PG11` (TX_EN), `PG13` (TXD0), `PG14` (TXD1) |

---

## 3. Signal Flow & Power Domain Topology

- **Bridge Domain (`3.3V_BRIDGE`):** Powered continuously by `5VSB` / PoE via the bridge buck-boost + LDO regulators.
- **Target Flash Domain (`VCC_FLASH`):** Sensed directly from Pin 8 (`VCC`) of the target motherboard's SPI BIOS chip (`3.3V`, `1.8V`, or `0V` when the motherboard PSU is completely off).
- **Isolation Boundary (`Ioff`):** `SN74AVC4T774` sits between `3.3V_BRIDGE` (Port A) and `VCC_FLASH` (Port B). When `VCC_FLASH = 0V`, its `Ioff` circuitry places all Port B pins into high-impedance (Hi-Z) so the bridge never back-powers an unpowered chipset through ESD protection diodes.

---

## 4. `TI TS3A27518E` (24-Pin TSSOP/WQFN) — 6-Channel 2:1 SPI Bus Mux

`TS3A27518E` is powered by `VCC_FLASH` with `EN#` tied to `GND`. `MUX_SEL = LOW (0)` connects `COMx` to `NCx` (Bridge verifies flash); `MUX_SEL = HIGH (1)` connects `COMx` to `NOx` (Legacy PCH owns flash).

| Pin (TSSOP-24) | Pin Name | Connected Net | Description / Notes |
| :--- | :--- | :--- | :--- |
| **1** | `IN1` | `BRIDGE_MUX_SEL` | Control select for Ch 1–3 (`PE2`). Add **10kΩ pull-up to `VCC_FLASH`** so an unpowered bridge defaults to PCH ownership! |
| **2** | `NO1` | `PCH_SPI_CS#` | Motherboard PCH Chip Select input. |
| **3** | `COM1` | `FLASH_PIN1_CS#` | To SPI Flash Pin 1 (`/CS`). |
| **4** | `NC1` | `LS_B1_CS#` | From Level Shifter Port B (`CS#`). |
| **5** | `NO2` | `PCH_SPI_CLK` | Motherboard PCH Clock input. |
| **6** | `COM2` | `FLASH_PIN6_CLK` | To SPI Flash Pin 6 (`CLK`). |
| **7** | `NC2` | `LS_B2_CLK` | From Level Shifter Port B (`CLK`). |
| **8** | `NO3` | `PCH_SPI_MOSI` | Motherboard PCH MOSI / IO0 input. |
| **9** | `COM3` | `FLASH_PIN5_DI` | To SPI Flash Pin 5 (`DI` / IO0). |
| **10** | `NC3` | `LS_B3_MOSI` | From Level Shifter Port B (`MOSI`). |
| **11** | `GND` | `GND` | Common ground plane. |
| **12** | `EN#` | `GND` | Active-low enable (tied to GND so switch is active whenever `VCC_FLASH` is present). |
| **13** | `NC4` | `LS_B4_MISO` | To Level Shifter Port B (`MISO`). |
| **14** | `COM4` | `FLASH_PIN2_DO` | To SPI Flash Pin 2 (`DO` / IO1). |
| **15** | `NO4` | `PCH_SPI_MISO` | Motherboard PCH MISO / IO1 input. |
| **16** | `NC5` | `LS2_B1_WP#` | From Level Shifter #2 (`WP#` control). |
| **17** | `COM5` | `FLASH_PIN3_WP#` | To SPI Flash Pin 3 (`/WP` / IO2). |
| **18** | `NO5` | `PCH_SPI_WP#` | Motherboard PCH `/WP` line (or board pull-up). |
| **19** | `NC6` | `VCC_FLASH` (via 10kΩ) | Pull `/HOLD` high during Bridge read so flash isn't paused. |
| **20** | `COM6` | `FLASH_PIN7_HOLD#` | To SPI Flash Pin 7 (`/HOLD` / `/RESET` / IO3). |
| **21** | `NO6` | `PCH_SPI_HOLD#` | Motherboard PCH `/HOLD` line. |
| **22** | `IN2` | `BRIDGE_MUX_SEL` | Tied together with Pin 1 (`IN1`) so all 6 channels switch synchronously. |
| **23** | `VCC` | `VCC_FLASH` | Decouple with 100nF X7R ceramic capacitor to GND close to pin. |
| **24** | `GND` | `GND` | Common ground plane. |

---

## 5. `TI SN74AVC4T774` (16-Pin TSSOP/VQFN) — Directional SPI Level Shifter

Unlike auto-sensing translators (such as `TXB0104`, which oscillate on long SPI clip ribbons), `SN74AVC4T774` provides explicit per-bit direction pins (`DIR1`–`DIR4`) and active-low `OE#`, remaining stable at 40–50 MHz SPI over a `Pomona 5250` test clip.

| Pin (TSSOP-16) | Pin Name | Connected Net | Direction / Logic State |
| :--- | :--- | :--- | :--- |
| **1** | `VCCA` | `3.3V_BRIDGE` | Decouple with 100nF to GND. |
| **2** | `DIR1` | `3.3V_BRIDGE` | `HIGH` = `A1 → B1` (Output to Flash). |
| **3** | `DIR2` | `3.3V_BRIDGE` | `HIGH` = `A2 → B2` (Output to Flash). |
| **4** | `A1` | `BRIDGE_SPI1_CS#` | Bridge MCU Chip Select (`PA4`). |
| **5** | `A2` | `BRIDGE_SPI1_SCK` | Bridge MCU SPI Clock (`PA5`). |
| **6** | `A3` | `BRIDGE_SPI1_MOSI` | Bridge MCU SPI MOSI (`PD7`). |
| **7** | `A4` | `BRIDGE_SPI1_MISO` | Bridge MCU SPI MISO (`PA6`, add 22Ω series damping resistor). |
| **8** | `GND` | `GND` | Common ground plane. |
| **9** | `OE#` | `BRIDGE_LS_OE#` | Active-low enable (`PE3`, `0` = Verify, `1` = Hi-Z). Pull up to `3.3V_BRIDGE` via 10kΩ. |
| **10** | `B4` | `LS_B4_MISO` | Connects to `TS3A27518E` Pin 13 (`NC4`). |
| **11** | `B3` | `LS_B3_MOSI` | Connects to `TS3A27518E` Pin 10 (`NC3`). |
| **12** | `B2` | `LS_B2_CLK` | Connects to `TS3A27518E` Pin 7 (`NC2`). |
| **13** | `B1` | `LS_B1_CS#` | Connects to `TS3A27518E` Pin 4 (`NC1`). |
| **14** | `DIR4` | `GND` | `LOW` = `B4 → A4` (Input from Flash DO to Bridge MISO). |
| **15** | `DIR3` | `3.3V_BRIDGE` | `HIGH` = `A3 → B3` (Output to Flash). |
| **16** | `VCCB` | `VCC_FLASH` | Decouple with 100nF to GND; also route via `100kΩ / 100kΩ` divider to STM32 ADC to sense `1.8V` vs `3.3V` vs `0V`. |

*(Optional second translator or `SN74AVC1T45`: translate `BRIDGE_FLASH_WP#` to `LS2_B1_WP#` on `TS3A27518E` Pin 16 for active write-protect control.)*

---

## 6. `BSS138` Open-Drain Reset Hold Circuit (`RST#`)

Motherboard front-panel `RESET#` headers typically sit at 3.3V via an onboard pull-up. Using an open-drain N-channel MOSFET guarantees the bridge can pull `RST#` to `0V` without ever injecting `3.3V` into a `1.8V` or unpowered reset domain.

```text
BRIDGE_RST_HOLD (PC0) ----[ 100Ω ]----+---- Gate (Pin 1) of BSS138 (SOT-23)
                                      |
                                    [10kΩ] (Fail-open pull-down to GND)
                                      |
                                     GND

Motherboard RST# Header (+) ------------ Drain (Pin 3) of BSS138  [+ SMAJ5.0A TVS to GND]
Motherboard RST# Header (-) ------------ Source (Pin 2) of BSS138 ---- GND
```

- **Pin 1 (Gate):** `PC0` (`RST_HOLD`) via 100Ω series resistor + 10kΩ pull-down to GND (`PC0 = HIGH` asserts `RST# = 0V`; `PC0 = LOW` or unpowered leaves `RST#` Hi-Z).
- **Pin 2 (Source):** Common `GND`.
- **Pin 3 (Drain):** Motherboard 2-pin `RESET` header positive pin, protected by a bidirectional `SMAJ5.0A` TVS diode to `GND`.

---

## 7. SPI Flash Interposer Pinout (`SOIC-8` / `Pomona 5250` Clip)

Keep the ribbon cable **under 10 cm (4 inches)** and interleave ground wires between `CLK` and `DI`/`DO` to prevent ringing above 25 MHz:

| Flash Pin | Standard SPI NOR Signal | Bridge Net Connection |
| :--- | :--- | :--- |
| **Pin 1** | `/CS` (Chip Select) | `FLASH_PIN1_CS#` (`TS3A27518E` Pin 3) |
| **Pin 2** | `DO` / `IO1` (MISO) | `FLASH_PIN2_DO` (`TS3A27518E` Pin 14) |
| **Pin 3** | `/WP` / `IO2` (Write Protect) | `FLASH_PIN3_WP#` (`TS3A27518E` Pin 17) |
| **Pin 4** | `GND` | `GND` (twist with `CLK` wire) |
| **Pin 5** | `DI` / `IO0` (MOSI) | `FLASH_PIN5_DI` (`TS3A27518E` Pin 9) |
| **Pin 6** | `CLK` (Serial Clock) | `FLASH_PIN6_CLK` (`TS3A27518E` Pin 6) |
| **Pin 7** | `/HOLD` / `IO3` | `FLASH_PIN7_HOLD#` (`TS3A27518E` Pin 20) |
| **Pin 8** | `VCC` (`1.8V` or `3.3V`) | `VCC_FLASH` (`TS3A27518E` Pin 23 & `74AVC4T774` Pin 16) |

> [!TIP]
> On an interposer PCB with a lifted flash chip or ZIF socket, `COM1`–`COM6` go to the flash chip pins and `NO1`–`NO6` go to the motherboard pads. When clipping directly onto an in-circuit soldered flash chip without cutting traces, hold `RST# = LOW` so the PCH's SPI pins stay Hi-Z, wire `COMx` to the clip, and leave `NOx` unconnected.

---

## 8. Discrete SPI TPM 2.0 Dual-Header Pinouts (Conflict-Free `SPI2`)

Install **either** a 12-pin (MSI) or 14-1 pin (ASUS) 3.3V module—**never both simultaneously**. Add 22Ω series damping resistors on `SCK` and `MISO`, and 10kΩ pull-ups on `CS#`, `RST#`, and `PIRQ#`.

### A. 12-Pin (`2x6`, 2.0mm Pitch) MSI `MS-4462` / `MS-4136` Header (Key = Pin 6)

| Header Pin | TPM Signal | `STM32H723` Pin (`SPI2`) | Electrical / Pull-Up Notes |
| :--- | :--- | :--- | :--- |
| **1** | `SPI_CLK` | `PD3` (`SPI2_SCK`) | 22Ω series damping resistor at STM32 pin. |
| **2** | `GND` | `GND` | Common ground plane. |
| **3** | `SPI_CS#` | `PB12` (`GPIO_OUT` / `SPI2_NSS`) | Software CS with 10kΩ pull-up to `3.3V_BRIDGE`. |
| **4** | `SPI_MISO` | `PC2` (`SPI2_MISO`) | 22Ω series damping resistor at TPM pin. |
| **5** | `TPM_RST#` | `PD8` (`GPIO_OUT`) | Active-low reset; 10kΩ pull-up to `3.3V_BRIDGE`. |
| **6** | **KEY (No Pin)** | *Blocked / Unconnected* | Physical polarization key. |
| **7** | `SPI_MOSI` | `PC3` (`SPI2_MOSI`) | Direct connection. |
| **8** | `+3.3V_VSB` | `3.3V_BRIDGE` | Decouple with `100nF + 4.7µF` X7R near header. |
| **9** | `NC` | *Unconnected* | Do not tie to power or ground. |
| **10** | `NC` | *Unconnected* | Reserved on MSI header. |
| **11** | `TPM_PIRQ#` | `PD9` (`GPIO_EXTI9`) | Optional active-low interrupt (10kΩ pull-up to `3.3V_BRIDGE`). |
| **12** | `GND` | `GND` | Common ground plane. |

### B. 14-1 Pin (`2x7`, 2.0mm Pitch) ASUS `TPM-SPI` Header (Key = Pin 12)

| Header Pin | TPM Signal | `STM32H723` Pin (`SPI2`) | Electrical / Pull-Up Notes |
| :--- | :--- | :--- | :--- |
| **1** | `SPI_CLK` | `PD3` (`SPI2_SCK`) | Shared with 12-pin header Pin 1. |
| **2** | `GND` | `GND` | Common ground plane. |
| **3** | `TPM_RST#` | `PD8` (`GPIO_OUT`) | Shared with 12-pin header Pin 5 (10kΩ pull-up). |
| **4** | `NC` | *Unconnected* | Leave floating. |
| **5** | `SPI_MISO` | `PC2` (`SPI2_MISO`) | Shared with 12-pin header Pin 4. |
| **6** | `+3.3V` | `3.3V_BRIDGE` | Main 3.3V supply rail. |
| **7** | `SPI_MOSI` | `PC3` (`SPI2_MOSI`) | Shared with 12-pin header Pin 7. |
| **8** | `GND` | `GND` | Common ground plane. |
| **9** | `SPI_CS#` | `PB12` (`GPIO_OUT` / `SPI2_NSS`) | Shared with 12-pin header Pin 3 (10kΩ pull-up). |
| **10** | `NC` | *Unconnected* | Leave floating. |
| **11** | `TPM_PIRQ#` | `PD9` (`GPIO_EXTI9`) | Shared with 12-pin header Pin 11 (10kΩ pull-up). |
| **12** | **KEY (No Pin)** | *Blocked / Unconnected* | Physical polarization key. |
| **13** | `+3.3V_VSB` | `3.3V_BRIDGE` | Tie directly to `3.3V_BRIDGE` alongside Pin 6. |
| **14** | `GND` | `GND` | Common ground plane. |

---

## 9. `TPS2051B` USB HSM Power Switch & USB-A Host Port

A **TI `TPS2051BDBVR`** (SOT-23-5, active-high enable) lets the `no_std` Rust firmware hard-cycle the USB HSM if it hangs and protects `5V_BRIDGE` against overcurrent faults (500 mA limit).

| `TPS2051B` Pin | Name | Connected Net | Circuit & Component Details |
| :--- | :--- | :--- | :--- |
| **1** | `IN` | `5V_BRIDGE` | Input 5V supply (`5VSB` or PoE buck output). Decouple with `1µF` X7R cap to GND. |
| **2** | `GND` | `GND` | Common ground plane. |
| **3** | `EN` | `PD10` (`HSM_PWR_EN`) | Active-high enable (`1` = HSM ON, `0` = HSM OFF). Add 10kΩ pull-down to GND. |
| **4** | `OC#` | `PD11` (`HSM_OC_FAULT#`) | Open-drain overcurrent fault (`0` = fault). Pull up to `3.3V_BRIDGE` via 10kΩ. |
| **5** | `OUT` | `HSM_VBUS_5V` | Switched 5V to USB-A Pin 1 (`100µF` bulk + `100nF` ceramic + `USBLC6-2SC6` TVS). |

| USB-A Receptacle Pin | Signal | `STM32H723` / Circuit Connection |
| :--- | :--- | :--- |
| **1** | `VBUS` | `HSM_VBUS_5V` (`TPS2051B` Pin 5) |
| **2** | `D-` | `PA11` (`USB_OTG_FS_DM`) via `USBLC6-2SC6` ESD diode |
| **3** | `D+` | `PA12` (`USB_OTG_FS_DP`) via `USBLC6-2SC6` ESD diode |
| **4** | `GND` | `GND` (tie shield to `GND` via `1MΩ` resistor + `4.7nF` cap) |
