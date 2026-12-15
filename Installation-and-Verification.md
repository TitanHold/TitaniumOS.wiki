# Installation & Verification

Before flashing or booting any TitaniumOS disk image, VHDX archive, or OTA payload, verify its cryptographic provenance independently using `ssh-keygen`, `sha512sum`, and `offutt-ctl`.

> [!CAUTION]
> **Experimental v1 Alpha Pre-Release ([`2026.12.15.4-alpha.1`](https://github.com/TitanHold/TitaniumOS/releases/tag/2026.12.15.4-alpha.1)):** Published test/development images use `--profile dev-autologin` (auto-login desktop with **no login prompt** and `tpm_insecure_fallback`) and experimental Alpha dev keys for hardware and VM evaluation only.
> - **Real Hardware USB:** Decompress `titaniumos-2026.12.15.4-amd64-titanium.img.zst` (`zstd -d`) and flash to USB via `dd`, Rufus (DD mode), or BalenaEtcher. ChromiumOS boots directly via `noinitrd` + `dm-verity` `PARTUUID` + writable `STATE` GPT partitions rather than read-only optical ISO 9660 `.iso` images.
> - **VMs:** Use `titaniumos-2026.12.15.4-amd64-titanium.qcow2.zst` (QEMU/KVM/Proxmox) or `titaniumos-2026.12.15.4-amd64-titanium.vhdx.zst` (Hyper-V Gen 2).
> - **Public Keys:** `allowed_signers`, `.bin.sig`, `.bin.offutt.sig.json`, and `titaniumos-2026.12.15.4-alpha-pubkeys.tar.gz` include public `{db,KEK,PK}.{crt,der}` UEFI certs and Offutt public keys only (zero private keys).

## 1. Hardware Checklist (`amd64-generic`)

- `x86_64-v2+` processor with Intel VT-d or AMD-Vi IOMMU
- Discrete or firmware TPM 2.0 (production `profiles/base` enforces pure TPM 2.0 `-tpm tpm2 -tpm_dynamic` paired with `0011-vboot-tpm2-uefi-nvread-authread.patch` for UEFI/OVMF/Hyper-V `TPMA_NV_AUTHREAD` NV spaces and `0012-libhwsec-tpm2-uefi-current-user-pcr11.patch` for PCR 11 user-session sealing)
- UEFI firmware supporting custom Secure Boot `PK` / `KEK` / `db` key enrollment
- 16 GB+ USB installer drive and `>= 32 GB` internal NVMe/SSD (A/B dual-slot root + kernel + encrypted stateful partition)

## 2. Verify Signed Artifacts & Offutt Catalog Offline

```bash
# 1. Verify release bundle checksums (if using packaged GCP/release archive)
sha512sum -c SHA512SUMS.txt

# 2. Verify OpenSSH ECDSA P-521 release signature (.sig) on disk image or full payload
ssh-keygen -Y verify \
  -f ./allowed_signers \
  -I release@titaniumos.org \
  -n titaniumos-images \
  -s ./titaniumos-2026.12.08.1-amd64-titanium.bin.sig \
  < ./titaniumos-2026.12.08.1-amd64-titanium.bin

# 3. Fetch signed Offutt catalog from your self-hosted Offutt instance and verify hybrid Ed25519 + ML-DSA-87 signatures & expiration
#    (Note: During Alpha, offutt.ca hosts static project documentation only; public OTA service launches in Q1 2027 Beta.)
curl -fsSLO https://<your-offutt-host>/api/v1/catalog.json
offutt-ctl verify-catalog \
  --catalog ./catalog.json \
  --pubkey ./offutt-ed25519.pub \
  --mldsa87-pubkey ./offutt-mldsa87.pub

# 4. Verify SHA-512, RSA-4096 metadata signature, and v2 bound hybrid Ed25519 + ML-DSA-87 payload signatures
offutt-ctl verify-payload \
  --file ./titaniumos-2026.12.08.1-full.bin \
  --rsa-pubkey ./update-payload-key.pub.pem \
  --ed25519-pubkey ./offutt-ed25519.pub \
  --mldsa87-pubkey ./offutt-mldsa87.pub \
  --channel stable \
  --version 2026.12.08.1 \
  --metadata-size <METADATA_SIZE_FROM_CATALOG> \
  --metadata-sig <METADATA_SIGNATURE_RSA> \
  --payload-sig <PAYLOAD_SIGNATURE_ED25519> \
  --mldsa87-sig <PAYLOAD_SIGNATURE_ML_DSA_87> \
  --expected-sha512 <SHA512_HEX>
```

Detached image PQC attestation bundles (`titaniumos-<VERSION>-amd64-titanium.bin.offutt.sig.json`) record `ML-DSA-87 + Ed25519 + RSA-4096 + SHA-512` signatures produced by `offutt-ctl sign-payload`.

## 3. Flash Physical Media or Launch Hyper-V Gen 2 VM

### Physical USB Installer
```bash
sudo dd if=./titaniumos-2026.12.08.1-amd64-titanium.bin \
  of=/dev/sdX bs=4M status=progress conv=fsync
sync
```

Enroll your UEFI Secure Boot `db`, `KEK`, and `PK` keys (see [Verified Boot & Key Management](Verified-Boot-and-Key-Management)), boot the USB drive, install to internal storage, and complete offline local account setup in OOBE.

### Hyper-V Generation 2 VHDX (Windows 11)
When testing `--hyperv` builds packaged via `scripts/gcp/package-build-archive.sh --with-vhdx`, use `scripts/hyperv/Setup-TitaniumOS-HyperV.ps1` (tracked in the repository alongside `scripts/hyperv/Capture-HyperV-Serial.ps1`) from an elevated Windows PowerShell 5.1+ prompt:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\hyperv\Setup-TitaniumOS-HyperV.ps1 `
  -VhdxZstPath .\vm\titaniumos-2026.12.08.1-amd64-titanium.vhdx.zst `
  -EnableTpm -ForceRecreate
```

- Streams `.vhdx.zst` decompression via Git for Windows `libzstd.dll` and checks the 8-byte `'vhdxfile'` magic header.
- Provisions a Generation 2 VM (`4` vCPUs, `4096 MB` static RAM, COM1 named pipe `\\.\pipe\titaniumos-com1`, optional vTPM 2.0 `-EnableTpm`).
- Validates optional `-UefiPkAuthPath`, `-UefiKekAuthPath`, and `-UefiDbAuthPath` `.auth` payloads; because Hyper-V Gen 2 does not support host-side WMI NVRAM injection of custom `PK`/`KEK`/`db`, enroll `.auth` files inside UEFI firmware before toggling `-EnableSecureBoot`.

## 4. Automated KVM 3-Boot & Tamper Verification (`verify-kvm.py`)

`scripts/gcp/verify-kvm.py` validates built images under OVMF UEFI + KVM across Boot 1, Boot 2 (persistent `encstateful` + TPM reset), and Boot 3 (orphan-vault recovery):

```bash
python3 scripts/gcp/verify-kvm.py \
  --profile base \
  --swtpm \
  --test-verity-tamper
```

- `--profile base|appliance|dev-autologin`: Selects expected rootfs/session assertions (e.g., `appliance` asserts zero `crosvm`/`vm_host_tools` artifacts; `base`/`appliance` auto-enable `--swtpm`).
- `--swtpm`: Attaches a `swtpm` TPM 2.0 emulator (`tpm-tis`) and tears it down across Boot 1 -> Boot 2 to verify `0011` (`TPM2_NV_Read` on `0x800005`) survives hardware TPM `#RESET`.
- `--test-verity-tamper`: Flips 1 bit inside `ROOT-A` on a throwaway copy and confirms `dm-verity` (`dm_verity.error_behavior=eio`) rejects boot.
- Confirms `sbsign`/`sbverify`, `vboot` `KERN-A`, zero unsigned `.ko` kernel modules, zero non-allowlisted SELinux AVC denials, zero seccomp `SIGSYS`, `ChromeOS` `lsb-release` / `TitaniumOS` `os-release`, and `hardened_malloc=ACTIVE` across all 10 listed daemons.

## 5. Post-Boot Runtime Audits

Once booted, verify active security invariants on the system:

```bash
# Confirm dm-verity root partition is active
sudo dmsetup status vroot

# Confirm KSPP sysctl enforcement (ptrace_scope = 2)
sysctl kernel.kptr_restrict kernel.yama.ptrace_scope kernel.io_uring_disabled kernel.unprivileged_bpf_disabled

# Confirm nftables guest isolation & default-drop input policy
sudo nft list table inet titaniumos_fw

# Confirm update_engine is pinned to Offutt + PQC ML-DSA-87 key
cat /etc/titaniumos/update_engine.conf

# Confirm Chromium PQC TLS & DuckDuckGo branding policies (zero overlapping keys)
cat /etc/chromium/policies/managed/titaniumos-hardening.json
cat /etc/chromium/policies/managed/titaniumos-branding.json

# Confirm hardened_malloc preload list (10 daemons) & signed kernel modules
cat /etc/titaniumos/hardened-malloc-daemons.list
cat /proc/sys/kernel/modules_disabled || true
```
