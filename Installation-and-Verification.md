# Installation & Verification

Before flashing any TitaniumOS disk image or OTA payload, verify its cryptographic provenance independently using `offutt-ctl`.

## 1. Hardware Checklist (`amd64-generic`)

- x86_64-v2+ processor with Intel VT-d or AMD-Vi IOMMU
- Discrete or firmware TPM 2.0
- UEFI firmware supporting custom Secure Boot `PK` / `KEK` / `db` key enrollment
- 16 GB+ USB installer drive and >= 32 GB internal NVMe/SSD (A/B dual-slot root + kernel + encrypted stateful partition)

## 2. Verify Signed Catalog & Payload Offline

```bash
# 1. Fetch signed Offutt catalog and verify its Ed25519 signature & expiration
curl -fsSLO https://offutt.titaniumos.org/api/v1/catalog.json
offutt-ctl verify-catalog \
  --catalog ./catalog.json \
  --pubkey ./offutt-ed25519.pub

# 2. Verify SHA-256, RSA-4096 metadata signature, and Ed25519 payload binding
offutt-ctl verify-payload \
  --file ./titaniumos-2026.12.05.0-full.bin \
  --rsa-pubkey ./update-payload-key.pub.pem \
  --ed25519-pubkey ./offutt-ed25519.pub \
  --metadata-size <METADATA_SIZE_FROM_CATALOG> \
  --metadata-sig <METADATA_SIGNATURE_RSA> \
  --payload-sig <PAYLOAD_SIGNATURE_ED25519> \
  --expected-sha256 <SHA256_HEX>
```

## 3. Flash Installer Media

```bash
sudo dd if=./titaniumos-2026.12.05.0-amd64-titanium.bin \
  of=/dev/sdX bs=4M status=progress conv=fsync
sync
```

Enroll your UEFI Secure Boot `db`, `KEK`, and `PK` keys (see [Verified Boot & Key Management](Verified-Boot-and-Key-Management)), boot the USB drive, install to internal storage, and complete offline local account setup in OOBE.

## 4. Post-Boot Runtime Audits

Once booted, verify active security invariants on the system:

```bash
# Confirm dm-verity root partition is active
sudo dmsetup status vroot

# Confirm KSPP sysctl enforcement
sysctl kernel.kptr_restrict kernel.yama.ptrace_scope kernel.io_uring_disabled kernel.unprivileged_bpf_disabled

# Confirm nftables guest isolation & default-drop input policy
sudo nft list table inet titaniumos_fw

# Confirm update_engine is pinned to Offutt
cat /etc/update_engine.conf
```
