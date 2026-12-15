# Titanium RoT Boot Protocol & Host Interface

> [!NOTE]
> Part of the planned **[Titanium RoT](Titanium-RoT)** hardware companion (`TitanHold/titanium-rot`). Website reference: [titaniumos.org/rot#state-machine](https://titaniumos.org/rot#state-machine).

To defeat Time-of-Check to Time-of-Use (TOCTOU) attacks and avoid electrical contention on shared SPI flash traces, Titanium RoT enforces a deterministic hardware power-on state machine and exposes a sandboxed Composite USB Gadget to the host OS.

---

## 1. Cold-Boot State Machine (`S0` – `S7`)

```mermaid
stateDiagram-v2
    [*] --> S0_STANDBY_INIT : 5VSB / PoE power
    S0_STANDBY_INIT --> S1_TRUST_ANCHOR_CHK : Clocks, SPI2 TPM, USB Host ready
    S1_TRUST_ANCHOR_CHK --> S2_FLASH_ACQUIRE : TPM SelfTest + HSM manifest OK
    S1_TRUST_ANCHOR_CHK --> S6_LOCKDOWN : Auth / HSM fail
    S2_FLASH_ACQUIRE --> S3_MEASURE_AND_EXTEND : VCC_FLASH stable + JEDEC 0x9F match
    S3_MEASURE_AND_EXTEND --> S4_POLICY_EVAL : SHA-256 DMA + PCR 0/1/7 extended
    S4_POLICY_EVAL --> S5_HANDOVER_RELEASE : PCRs match H_expected
    S4_POLICY_EVAL --> S6_LOCKDOWN : Measurement mismatch
    S5_HANDOVER_RELEASE --> S7_RUNTIME_MONITOR : Hi-Z mux handover + RST# release
    S7_RUNTIME_MONITOR --> S0_STANDBY_INIT : Host cold reset / power loss
```

| State | Trigger / Entry Condition | Bridge MCU Actions | Hardware Line States (`RST#`, `MUX_SEL`, `USB_DEV`) | Next State Transition |
| :--- | :--- | :--- | :--- | :--- |
| **`S0_STANDBY_INIT`** | Bridge receives `5VSB` / PoE power. | Initialize clocks, OOB Ethernet RMII, USB Host (`HSM_PWR_EN = HIGH`), and `SPI2` TPM (`TPM2_Startup(TPM_SU_CLEAR)`). | `RST# = LOW` (Held) · `MUX_SEL = 0` · `USB_DEV = Off` | `S1_TRUST_ANCHOR_CHK` |
| **`S1_TRUST_ANCHOR_CHK`** | TPM & USB Host ready. | Verify `TPM2_SelfTest`, open authenticated session to USB HSM, and load signed golden manifest (`H_expected`) + policy flags. | `RST# = LOW` · `MUX_SEL = 0` · `USB_DEV = Off` | `S2_FLASH_ACQUIRE` *(OK)* or `S6_LOCKDOWN` *(fail)* |
| **`S2_FLASH_ACQUIRE`** | Golden manifest loaded in RAM. | Sense `VCC_FLASH` via ADC divider; enable `SN74AVC4T774` (`LS_OE# = LOW`); issue JEDEC `0x9F` (`RDID`). | `RST# = LOW` · `MUX_SEL = 0` · `LS_OE# = LOW` | `S3_MEASURE_AND_EXTEND` |
| **`S3_MEASURE_AND_EXTEND`** | Flash JEDEC ID matches expected chip geometry. | Stream-read BIOS flash (`0x000000..END`) via `SPI1` DMA (~400 ms for 8 MB), compute SHA-256 digests, and extend TPM `PCR 0`, `1`, and `7`. | `RST# = LOW` · `MUX_SEL = 0` · `LS_OE# = LOW` | `S4_POLICY_EVAL` |
| **`S4_POLICY_EVAL`** | Full flash read complete; PCRs extended. | Call `TPM2_PCR_Read` on `PCR 0/1/7`; compare against `H_expected` and optionally run `TPM2_PolicyPCR` unseal test. | `RST# = LOW` · `MUX_SEL = 0` · `LS_OE# = LOW` | `S5_HANDOVER_RELEASE` *(match)* or `S6_LOCKDOWN` *(mismatch)* |
| **`S5_HANDOVER_RELEASE`** | Hash matches baseline policy. | Tristate `SPI1` pins, disable level shifter (`LS_OE# = HIGH`), set `MUX_SEL = 1`, release `RST#` to Hi-Z, enable USB Gadget, send dual-signed boot quote OOB. | `RST# = Hi-Z` · `MUX_SEL = 1` · `LS_OE# = HIGH` · `USB_DEV = On` | `S7_RUNTIME_MONITOR` |
| **`S6_LOCKDOWN`** | Hash mismatch, SPI error, or JTAG tamper. | Keep `RST# = LOW` permanently (or switch mux to internal read-only recovery flash); sign tamper alert with USB HSM and send OOB immediately. | `RST# = LOW` (Locked) · `MUX_SEL = 0` · `USB_DEV = Off` | Manual admin recovery via OOB plane |
| **`S7_RUNTIME_MONITOR`** | Legacy / TitaniumOS host running. | Watch JTAG `TCK`/`TMS` pins for debug probes, proxy filtered CCID/WinUSB commands, and track host watchdog heartbeats. | `RST# = Hi-Z` · `MUX_SEL = 1` · `USB_DEV = On` | `S0_STANDBY_INIT` *(on cold reset / power loss)* |

---

## 2. Safe SPI Bus Multiplexing Handover Sequence

1. **Pre-Assertion (Before Host Power-On):** Because the bridge runs on `5VSB`, `PC0` (`RST_HOLD = HIGH`) pulls `RST#` low via the `BSS138` MOSFET *before* main ATX `3.3V`/`12V` rails come up. When the user presses power, the PCH remains held in reset with its SPI pins in Hi-Z.
2. **Flash Deselection & De-Glitching:** While `MUX_SEL = 0`, drive `SPI1_CS#` HIGH for at least **100 µs** (`tSHSL`) after the final byte so the SPI NOR flash exits any active `0x03`/`0x0B` read cleanly.
3. **High-Impedance Isolation Prior to Mux Toggle:**
   - **Step A:** Reconfigure `STM32H723` `SPI1_SCK`, `SPI1_MOSI`, `SPI1_MISO`, and `SPI1_CS#` GPIOs to **Analog / Hi-Z input mode**.
   - **Step B:** Drive `SN74AVC4T774` `LS_OE#` (`PE3`) **HIGH**, isolating both A and B transceiver ports.
   - **Step C:** Toggle `TS3A27518E` `MUX_SEL = 1` (`PE2`), routing the SPI flash exclusively to the motherboard PCH.
   - **Step D:** Wait **10 µs** for analog switch settling (`tON` ~15 ns on `TS3A27518E`), then release `RST_HOLD` (`PC0 = LOW` → `RST# = Hi-Z`), allowing the x86 CPU to fetch from reset vector `0xFFFFFFF0`.
4. **Optional Runtime Write-Protect Gate:** Assert the flash `WP#` pin and configure Status Register Block Protect bits (`BP0`–`BP2` + `SRP0`) during `S3` before handing the bus over to prevent runtime BIOS rootkit writes.

---

## 3. TPM 2.0 PCR Allocation & Dual-Signed Attestation

Use **Locality 0/2** on the private `SPI2` TPM 2.0 while blocking the host OS from raw Locality 4 reset commands:

- **PCR 0 (Core System Firmware):** SHA-256 of the static UEFI/BIOS firmware volume (masking out mutable NVRAM/CMOS sectors).
- **PCR 1 (Platform Configuration & NVRAM):** SHA-256 of mutable UEFI NVRAM / SMBIOS / CMOS variable sectors (detects boot-order or Secure Boot variable drift).
- **PCR 2 (Option ROMs):** SHA-256 of discrete PCIe/NIC option ROM regions mapped inside the SPI image.
- **PCR 7 (Bridge Policy & JTAG Bus State):** SHA-256 of the bridge security policy version + physical JTAG tamper status (`0x00` = clean, `0x01` = probe detected).

### Reference Rust Verification & Attestation Logic

```rust
// Executed in S3_MEASURE_AND_EXTEND & S4_POLICY_EVAL on STM32H723 Bridge MCU
fn verify_and_attest_platform(
    tpm: &mut SpiTpm2,
    hsm: &mut UsbHsmSession,
    flash: &mut SpiFlashReader,
    manifest: &SignedManifest,
) -> Result<AttestationQuote, SecurityError> {
    let bios_code_digest = flash.sha256_region_excluding(
        0x000000,
        flash.size(),
        manifest.nvram_offset,
        manifest.nvram_length,
    )?;

    let nvram_digest = flash.sha256_region(manifest.nvram_offset, manifest.nvram_length)?;
    let jtag_state_digest = sha256(&[manifest.policy_version, check_jtag_tamper_pins() as u8]);

    tpm.pcr_extend(0, TpmAlg::Sha256, &bios_code_digest)?;
    tpm.pcr_extend(1, TpmAlg::Sha256, &nvram_digest)?;
    tpm.pcr_extend(7, TpmAlg::Sha256, &jtag_state_digest)?;

    let actual_pcr0 = tpm.pcr_read(0, TpmAlg::Sha256)?;
    let actual_pcr1 = tpm.pcr_read(1, TpmAlg::Sha256)?;
    let actual_pcr7 = tpm.pcr_read(7, TpmAlg::Sha256)?;

    if actual_pcr0 != manifest.expected_pcr0 || actual_pcr7 != manifest.expected_pcr7 {
        let alert = build_tamper_payload(&actual_pcr0, &actual_pcr1, &actual_pcr7);
        let sig = hsm.sign_ecdsa_p256(HSM_ALERT_KEY_ID, &alert)?;
        oob_network_send_urgent(&alert, &sig);
        return Err(SecurityError::FirmwareMeasurementMismatch);
    }

    let nonce = fetch_oob_or_monotonic_nonce()?;
    let tpm_quote = tpm.quote(&[0, 1, 7], &nonce)?; // Signed by discrete TPM AK
    let hsm_countersig = hsm.sign_ecdsa_p256(HSM_ATTEST_KEY_ID, &tpm_quote.raw_bytes)?;

    Ok(AttestationQuote {
        tpm_quote,
        hsm_countersig,
        nvram_drift: actual_pcr1 != manifest.expected_pcr1,
    })
}
```

**Why Dual-Signing Matters:** The **SPI TPM 2.0 Attestation Key (AK)** proves mathematically that PCRs came from hardware `TPM2_PCR_Extend` operations inside the discrete TPM, while the **USB HSM countersignature** binds the quote to the fleet PKI identity so swapping the physical TPM header module cannot forge a valid OOB quote.

---

## 4. Host-Facing Composite USB Gadget Protocol

### Protocol Trade-Off Comparison

| USB Gadget Class / Protocol | OS Driver Friction (Legacy Windows & Linux) | Security Isolation & Attack Surface | Throughput & Latency | Role in Titanium RoT |
| :--- | :--- | :--- | :--- | :--- |
| **1. USB CCID (Smart Card)** | **Zero-Driver:** Native `usbccid.sys` (Win XP+) and `pcscd`/`libccid` (Linux); exposes PKCS#11 & CAPI/CNG. | **Very High:** APDU command whitelist blocks key export and admin PIN resets. | Low–Moderate (~50–200 KB/s) | **Interface 0:** Primary cryptographic signing & auth token. |
| **2. WinUSB / WCID Bulk** | **Near-Zero:** MS OS 2.0 descriptors auto-load `winusb.sys` (Win 8+); `libusb` on Linux. | **High:** Narrow binary RPC schema (`GetPCRQuote`, `SendHeartbeat`, `RequestKeyUnseal`) with zero IP stack. | High (USB 2.0 FS/HS) | **Interface 1:** Host watchdog daemon & filtered quote/unseal proxy. |
| **3. USB CDC-ACM / HID** | **Zero-Driver:** HID works everywhere; CDC-ACM native on Linux & Win 10+. | **High:** COBS-framed CBOR or 64-byte HID interrupt reports. | Low (64 KB/s – 1 MB/s) | **Fallback Watchdog:** Dead-simple heartbeat on locked-down OSes. |
| **4. USB-Ethernet (`RNDIS`/`ECM`)** | **Moderate:** Needs dual USB configuration for Win vs. Linux; blocked by some GPOs. | **Lowest:** Exposes a full TCP/IP stack (`smoltcp`/`lwIP`) to an untrusted host OS. | High (~10–35 MB/s) | **Recovery Mode Only:** Not recommended for always-on runtime. |

### Recommended Composite Device (`USB_OTG_HS` on `PB14`/`PB15`)

- **Interface 0 — Standard USB CCID (`0x0B` Smart Card Class):** Presents a hardware smart card reader (`Titanium RoT Virtual PKCS#11 Token`). An internal **APDU Policy Filter** forwards `COMPUTE DIGITAL SIGNATURE` or `INTERNAL AUTHENTICATE` commands to the USB HSM *only* while `S7_RUNTIME_MONITOR` heartbeats and PCR states remain valid.
- **Interface 1 — Vendor-Specific Bulk (`WinUSB` / `libusb`):** Pairs with a static-compiled Rust host daemon for:
  1. **Challenge-Response Heartbeats:** Every 5–10 seconds, the daemon signs/hashes a 16-byte nonce and critical service state; missed heartbeats trigger an immediate OOB HSM-signed alert.
  2. **Filtered Attestation / Unseal Proxy:** Lets authorized TitaniumOS or legacy services request a `TPM2_Quote` or unseal PCR-bound keys without exposing raw `/dev/tpm0` locality commands (`TPM2_Clear`, dictionary-attack lockout abuse).
