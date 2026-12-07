# Titanium RoT (Future Hardware Project)

> [!NOTE]
> **Status: Planned / Architectural Specification** · **Target Repository:** `adpaolucci/titanium-rot` (Open-Source Hardware & `no_std` Rust Firmware) · **Website Spec:** [titaniumos.org/rot.html](https://titaniumos.org/rot.html)

**Titanium RoT** is a planned external, non-invasive **Platform Root of Trust (PRoT) and Out-of-Band (OOB) Bridge** designed for generic and legacy `x86_64` workstations. Built around an **STM32H723ZGT6** microcontroller running bare-metal Rust (`no_std`), it orchestrates two modular, off-the-shelf hardware trust anchors—a **discrete SPI TPM 2.0 module** and a **USB Hardware Security Module (HSM)**—while physically gating the host motherboard's **SPI BIOS flash** and **`RST#` reset line** before x86 code execution begins.

---

## Executive Summary & Problem Statement

Commodity and legacy x86 workstations lack Google's proprietary **Titan (`cr50`/`ti50`)** silicon, Intel Boot Guard key ownership, and Baseboard Management Controllers (BMCs). As documented in the TitaniumOS [Threat Model](Threat-Model), software-only integrity checks run on an untrusted host CPU and cannot prevent pre-boot SPI flash rootkits, physical JTAG debug implants, or OS-level compromises that silence host telemetry.

Titanium RoT closes this below-OS firmware gap without replacing the motherboard or modifying vendor-certified equipment:

1. **Zero-Soldering Physical Tap:** Attaches via a non-invasive `SOIC-8` / `WSON-8` flash clip (`Pomona 5250` or flex interposer), front-panel `RESET#` jumper, and internal 9-pin USB 2.0 header.
2. **Pre-Boot Reset & Bus Gating:** Powered continuously from `5VSB` standby power (or isolated PoE), the bridge holds `RST#` low, isolates the motherboard PCH via a `TS3A27518E` SPI multiplexer, hashes the SPI BIOS flash via DMA, and extends TPM 2.0 PCRs before releasing the CPU.
3. **Out-of-Band Attestation:** Dual-signs boot measurements (discrete TPM 2.0 Attestation Key + USB HSM fleet key) and reports posture and tamper alerts over an isolated `10/100 Ethernet` (`RMII`) uplink.

---

## Target Environments

| Environment | Primary Pain Point | How Titanium RoT Helps |
| :--- | :--- | :--- |
| **Generic x86 TitaniumOS Systems** | Commodity UEFI firmware lacks owner-verified SPI flash boot gating below `vboot` / Secure Boot. | Acts as an external Stage 0 PRoT verifying SPI BIOS flash prior to x86 reset vector execution (`0xFFFFFFF0`). |
| **Healthcare & Clinical Modalities** | Medical imaging workstations, OCT/retinal scanners, and lab analyzers run 10–15+ years on legacy x86 boards that cannot be replaced without recertification. | Satisfies HIPAA, Ontario PHIPA, FDA Section 524B, and cyber-insurance continuous integrity and auditability requirements without voiding service contracts. |
| **OT / ICS & Air-Gapped Terminals** | CNC controllers, substation hosts, and defense/air-gapped terminals face evil-maid SPI implants and physical JTAG tampering. | Detects flash tampering, unauthorized JTAG probes, and ransomware-killed OS watchdogs completely out-of-band. |

---

## Strategic Positioning & Competitive Landscape

Titanium RoT occupies an architectural white space across four adjacent industry categories:

| Category | Representative Vendors / Projects | Core Capability | Limitation for Legacy / Generic x86 |
| :--- | :--- | :--- | :--- |
| **Silicon PRoT Controllers** | Microchip (`CEC1736`), Lattice (`MachXO3D` / Cerberus), Google (`OpenTitan`), Winbond (`W77Q`) | NIST SP 800-193 bus interposing, reset-hold gating, SPI write filtering. | Bare BGA/QFN ICs sold to OEMs for new server PCBs; no retrofit modules or OOB fleet stack. |
| **Software Firmware Posture** | Eclypsium, Binarly, TrenchBoot (`9elements`) | UEFI/BIOS vulnerability scanning, drift detection, DRTM. | Relies on host OS agents or existing server BMCs; blind if host OS is compromised or powered off. |
| **Out-of-Band (OOB) Add-Ons** | PiKVM, JetKVM, NanoKVM, Intel vPro / AMT | Non-invasive physical power/reset tapping and remote KVM recovery. | Provides KVM/power recovery without cryptographic SPI/JTAG posture verification. |
| **USB HSMs & Bench Debuggers** | Yubico (`YubiHSM 2`), Nitrokey (`Nitrokey HSM 2`), Olimex, Total Phase | PKCS#11 key storage or manual USB-to-JTAG/SPI read/write adapters. | No autonomous cold-boot gating, PCR measurement, or continuous OOB attestation. |

**Value Proposition:** Combines the non-invasive physical installation footprint of an OOB add-on board with OpenTitan-style SPI flash boot gating, using off-the-shelf FIPS/EAL-certified TPM 2.0 and USB HSM modules to avoid rolling custom cryptographic silicon.

---

## System Architecture

```mermaid
flowchart TB
    OOB["Out-of-Band Management Plane (10/100 Ethernet RMII · Isolated mTLS)"]
    HSM["USB HSM (Nitrokey HSM 2 / YubiHSM 2 · USB_OTG_FS via TPS2051B)"]
    TPM["Discrete SPI TPM 2.0 (SLB9670 / NPCT750 · SPI2 · 12-Pin or 14-1 Pin)"]
    MCU["Titanium RoT Bridge MCU (STM32H723ZGT6 · bare-metal no_std Rust · 5VSB/PoE)"]
    HOST["Legacy / Generic Host PC (Internal 9-Pin USB: CCID PKCS#11 + WinUSB RPC)"]
    RST["Motherboard JTAG / RST# (BSS138 Open-Drain Reset Hold + Tamper Sense)"]
    LS["Vcc-Isolated Shifter (TI SN74AVC4T774 · 1.8V/3.3V Ioff Hi-Z)"]
    MUX["High-Speed SPI Bus Mux (TI TS3A27518E · 10k pull-up fail-safe)"]
    PCH["Legacy Motherboard PCH (BIOS SPI Controller)"]
    FLASH["Motherboard SPI BIOS Flash (SOIC-8 / WSON-8 Clip · Pomona 5250)"]

    OOB <-->|"RMII"| MCU
    HSM <-->|"USB 2.0 Host"| MCU
    MCU <-->|"Dedicated SPI2"| TPM
    HOST <-->|"USB_OTG_HS Gadget"| MCU
    MCU -->|"PC0 RST_HOLD / GPIO"| RST
    MCU -->|"SPI1"| LS
    MCU -->|"PE2 MUX_SEL"| MUX
    LS <-->|"Sel=0: Verify"| MUX
    PCH <-->|"Sel=1: Normal"| MUX
    MUX <-->|"COM1-COM6"| FLASH
```

### Separation of Trust Roles

1. **STM32H723 Bridge MCU (`no_std` Rust):** Controls physical bus multiplexing, holds/releases `RST#`, hashes the SPI BIOS flash via DMA, monitors JTAG tamper pins, proxies restricted USB gadget commands, and manages the isolated Ethernet mTLS uplink.
2. **Discrete SPI TPM 2.0 (Infineon `SLB9670` / Nuvoton `NPCT750`):** Acts as the immutable PCR state machine (`TPM2_PCR_Extend`), enforces `TPM2_PolicyPCR` key sealing, and signs hardware `TPM2_Quote` structures using its internal Attestation Key (AK).
3. **USB HSM (Nitrokey HSM 2 / YubiHSM 2):** Stores non-exportable fleet signing keys and golden manifest verification keys, countersigning TPM quotes for OOB telemetry and providing policy-gated signing operations to the host OS.

---

## Bridge Compute Comparison: Bare-Metal Rust (`STM32H723`) vs. Embedded Linux SoC (`Rockchip RV1106`)

| Dimension | Compact Linux SoC (`Rockchip RV1106`) | Bare-Metal / RTOS Rust (`STM32H723ZGT6`) |
| :--- | :--- | :--- |
| **Cold-Boot Gating Latency** | **Slow (1.5–4 s):** BootROM → SPL → U-Boot → Linux → daemon; creates an `RST#` race condition without an external fail-closed hardware latch. | **Instant (< 15 ms wake; < 400 ms verify):** Jumps straight to Rust `#[entry]` on `5VSB`; DMA-hashes 8 MB SPI flash + SHA-256 before monitor wake. |
| **USB HSM & TPM 2.0 Stack** | **Turnkey:** Mainline Linux `tpm_tis_spi`, `libusb`, `OpenSC`, and `libyubihsm` allow fast prototyping. | **Minimalist `no_std`:** ~400 lines of TIS SPI framing + `embassy-usb` CCID host driver for Nitrokey HSM 2 / SmartCard-HSM. |
| **Attack Surface & Patching** | **Large (~10M+ lines of C):** Kernel, U-Boot, OpenSSL, and libc require continuous CVE patching and `dm-verity` rootfs maintenance. | **Minimal (~15k–30k lines of Rust):** Memory-safe `no_std` firmware with MPU isolation, zero filesystem/shell, and STM32 SBSFU secure boot. |
| **Standby Power (`5VSB`)** | ~150–300 mA @ 5V with DDR RAM and eMMC/NAND rails. | ~30–60 mA @ 3.3V from single-chip LQFP-144; safe on legacy ATX `5VSB` rails. |

**Hybrid Two-Stage Strategy:** Prototype electrical mux timing and attestation flows rapidly on an `RV1106` (`Luckfox Pico Max`) if desired for Stage 1 bench bring-up, then target bare-metal `no_std` Rust (`embassy-stm32` + `embassy-usb` + `embassy-net`) on `STM32H723ZGT6` for deterministic sub-second boot gating and minimal attack surface.

---

## Three-Phase Development Roadmap

1. **Phase 1 — Bench Validation (`Nucleo-H723ZG` + Breakout Modules):** Wire `TS3A27518E` and `SN74AVC4T774` TSSOP breakout boards, connect a `Pomona 5250` SOIC-8 test clip to a target x86 motherboard, and validate `S0`–`S5` reset-hold and SPI handover timing.
2. **Phase 2 — `no_std` Rust Firmware (`embassy-stm32`):** Implement SPI TIS TPM 2.0 framing (`PCR_Extend` / `Quote`), USB Host CCID/HSM session handling, composite `embassy-usb` CCID + WinUSB device descriptors, and `embassy-net` mTLS OOB reporting.
3. **Phase 3 — 4-Layer Carrier PCB & TitaniumOS Integration:** Spin a compact 4-layer KiCad PCB integrating dual 12/14-pin TPM headers, `TPS2051B` USB-A HSM port, internal 9-pin USB header, and OOB Ethernet jack, paired with a `titanium-rot` watchdog daemon in TitaniumOS.

---

## Detailed Design Pages

- **[Titanium RoT Hardware Design](Titanium-RoT-Hardware-Design)** — Prototype BoM, conflict-free `STM32H723ZGT6` pin allocation, `TS3A27518E` / `SN74AVC4T774` schematics, `BSS138` reset gate, dual 12/14-1 pin TPM headers, and `TPS2051B` HSM power switch.
- **[Titanium RoT Boot Protocol](Titanium-RoT-Boot-Protocol)** — `S0`–`S7` cold-boot state machine, safe SPI bus handover sequence, TPM 2.0 PCR map and Rust attestation flow, and host-facing Composite USB Gadget protocol.
