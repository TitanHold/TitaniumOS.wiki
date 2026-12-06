# Verified Boot & Key Management

TitaniumOS eliminates reliance on pre-shared developer test keys or third-party UEFI CAs. All firmware, OS partition, and OTA signing keys are owner-generated offline using `scripts/generate-keys.sh`.

## Key Hierarchy (`scripts/generate-keys.sh`)

Run on an air-gapped machine (`umask 077` enforced; all private keys receive mode `0600` inside `0700` subdirectories):

```bash
./scripts/generate-keys.sh --out-dir ./titaniumos-keys --bits 4096
```

| Subdirectory | Generated Files | Algorithm | Purpose & Deployment Target |
| :--- | :--- | :--- | :--- |
| `uefi/` | `PK.key`, `PK.crt`, `PK.der`, `KEK.*`, `db.*` (plus `.esl` when `efitools` installed) | RSA-4096 + X.509 SHA-256 | Owner UEFI Secure Boot root hierarchy. Keep `*.key` offline; enroll `db.der`, `KEK.der`, and `PK.der` into UEFI firmware. |
| `vboot/` | `root_key.pem`, `recovery_key.pem`, `kernel_data_key.pem` (+ `.pub.pem`, `.vbprivk`/`.vbpubk` if `futility` present) | RSA-4096 | ChromiumOS `vboot` image & kernel partition verification. |
| `offutt/` | `offutt-ed25519.key`, `offutt-ed25519.pub`, `update-payload-key.pem`, `update-payload-key.pub.pem` | Ed25519 + RSA-4096 | Offutt catalog & OTA payload signing. Keep `.key`/`.pem` offline; embed `*.pub*` into `/usr/share/update_engine/` (and `offutt-ed25519.pub` on `offutt-server`). |

If `offutt-ctl` (from `adpaolucci/Offutt`) is present on `PATH` or passed via `--offutt-ctl`, `generate-keys.sh` delegates Offutt key generation directly to `offutt-ctl keygen`; otherwise it uses OpenSSL 3 (`ED25519` + `RSA`) to produce byte-compatible PKCS#8/SPKI PEM files.

## UEFI Secure Boot Enrollment Checklist

1. Enter UEFI firmware setup on the target `amd64-generic` host.
2. Enable **TPM 2.0** and **Intel VT-d / AMD-Vi (IOMMU)**; disable Legacy/CSM boot.
3. Clear factory Secure Boot databases (`Reset to Setup Mode`) to evict default Microsoft/OEM keys.
4. Enroll keys in strict order:
   1. **Signature Database (`db`)**: `uefi/db.der` (or `db.esl`)
   2. **Key Exchange Key (`KEK`)**: `uefi/KEK.der` (or `KEK.esl`)
   3. **Platform Key (`PK`)**: `uefi/PK.der` (transitions firmware back to **User Mode**)
5. Set a UEFI firmware supervisor password so keys and IOMMU settings cannot be silently disabled offline.

## Mandatory RootFS Verification

`scripts/build-image.sh` explicitly passes `--enable_rootfs_verification --noenable_boot_cache` to `cros_sdk -- build_image` and aborts immediately with exit code `1` if `--noenable_rootfs_verification` appears in arguments.
