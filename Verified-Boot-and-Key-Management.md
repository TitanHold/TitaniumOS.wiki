# Verified Boot & Key Management

TitaniumOS eliminates reliance on pre-shared developer test keys or third-party UEFI CAs. All firmware, OS partition, release image, and OTA signing keys are owner-generated offline using `scripts/generate-keys.sh` and encrypted at rest using `scripts/encrypt-keys.sh`.

## Key Hierarchy (`scripts/generate-keys.sh`)

Run on an air-gapped machine (`umask 077` enforced; all private keys receive mode `0600` inside `0700` subdirectories; RSA-2048 is explicitly prohibited):

```bash
./scripts/generate-keys.sh \
  --out-dir ./titaniumos-keys \
  --bits 4096 \
  --vboot-root-bits 8192 \
  --release-identity release@titaniumos.org \
  --offutt-ctl /path/to/offutt-ctl
```

| Subdirectory | Generated Files | Algorithm | Purpose & Deployment Target |
| :--- | :--- | :--- | :--- |
| `uefi/` | `PK.key`, `PK.crt`, `PK.der`, `KEK.*`, `db.*` (plus `.esl` and signed `.auth` when `efitools` is installed) | **RSA-4096** + X.509 SHA-256 | Owner UEFI Secure Boot root hierarchy (`PK` self-signed, `KEK` signed by `PK`, `db` signed by `KEK`). Keep `*.key` offline; enroll `db`, `KEK`, and `PK` (`.der`/`.esl`/`.auth`) into UEFI firmware. |
| `vboot/` | `root_key.pem`, `recovery_key.pem`, `kernel_data_key.pem` (+ `.pub.pem`, `.vbprivk`/`.vbpubk` if `futility` present) | **RSA-8192** (`root_key`, `recovery_key`) + **RSA-4096** (`kernel_data_key`) + **SHA-512** (`--hash_alg 3`) | ChromiumOS `vboot` image & `KERN-A`/`KERN-B` partition verification (`futility vbutil_kernel`). |
| `release/` | `id_ecdsa`, `id_ecdsa.pub`, `allowed_signers` | OpenSSH **ECDSA P-521** (`ecdsa-sha2-nistp521`) | Release artifact signing (`ssh-keygen -Y sign -n titaniumos-images`) for disk images (`.bin.sig`) and full OTA payloads (`.sig`). |
| `offutt/` | `offutt-ed25519.key/.pub`, `offutt-mldsa87.key/.pub`, `update-payload-key.pem/.pub.pem` | **Ed25519** + FIPS 204 **ML-DSA-87** + **RSA-4096** | Offutt hybrid catalog & OTA payload signing. Keep `.key`/`.pem` offline; embed `*.pub*` into `/usr/share/update_engine/` (and `.pub` files on `offutt-server`). |

When `offutt-ctl` (from `TitanHold/Offutt`) is present on `PATH` or passed via `--offutt-ctl`, `generate-keys.sh` delegates Offutt key generation directly to `offutt-ctl keygen`, creating `offutt-ed25519.{key,pub}`, FIPS 204 `offutt-mldsa87.{key,pub}` (`0600`/`0644`), and `update-payload-key.{pem,pub.pem}`. In OpenSSL-only mode, `generate-keys.sh` invokes `openssl genpkey -algorithm ML-DSA-87` if OpenSSL `>= 3.5` is available, or emits a non-fatal notice instructing release operators to re-run with `--offutt-ctl`.

## Encrypting Keys at Rest (`scripts/encrypt-keys.sh`)

```bash
./scripts/encrypt-keys.sh ./titaniumos-keys
```

- Stages keys inside `/dev/shm` tmpfs (`0700`) and encrypts PKCS#8 private keys (`uefi/{PK,KEK,db}.key`, `vboot/{root_key,recovery_key,kernel_data_key}.pem`, `offutt/update-payload-key.pem`, and OpenSSL-compatible `offutt/offutt-ed25519.key`) with **PKCS#8 `scrypt` + AES-256** (`openssl pkcs8 -topk8 -scrypt`).
- Re-encrypts `release/id_ecdsa` with OpenSSH `bcrypt` (`ssh-keygen -p -o -a 100`).
- Raw FIPS 204 `offutt/offutt-mldsa87.key` (and `offutt-ctl`-generated RFC 5958 v2 `offutt/offutt-ed25519.key`) must be kept on encrypted offline storage (e.g., LUKS2).
- During builds, supply passphrases via `TITANIUMOS_KEY_PASSPHRASE_FD` or `TITANIUMOS_KEY_PASSPHRASE_FILE`; `build-image.sh` never copies private signing keys into `cros_sdk` `.cache/` staging directories for Offutt payload keys.

## UEFI Secure Boot Enrollment Checklist

1. Enter UEFI firmware setup on the target `amd64-generic` host (for Hyper-V Gen 2 VMs, `Setup-TitaniumOS-HyperV.ps1` validates `.auth` payloads on the host, and enrollment still happens inside UEFI firmware before enabling Secure Boot).
2. Enable **TPM 2.0** (pure TPM 2.0 `-tpm tpm2 -tpm_dynamic` + `0011` + `0012` on `profiles/base` and `profiles/appliance`) and **Intel VT-d / AMD-Vi (IOMMU)**; disable Legacy/CSM boot.
3. Clear factory Secure Boot databases (`Reset to Setup Mode`) to evict default Microsoft/OEM keys.
4. Enroll keys in strict order:
   1. **Signature Database (`db`)**: `uefi/db.auth` (or `db.der` / `db.esl`)
   2. **Key Exchange Key (`KEK`)**: `uefi/KEK.auth` (or `KEK.der` / `KEK.esl`)
   3. **Platform Key (`PK`)**: `uefi/PK.auth` (or `PK.der` / `PK.esl`, transitioning firmware back to **User Mode**)
5. Set a UEFI firmware supervisor password so keys and IOMMU settings cannot be silently disabled offline.

## Mandatory RootFS Verification, Image Signing, & CI Check

- `scripts/build-image.sh` invokes `cros build-image --enable-rootfs-verification` (forcing `dm_verity.error_behavior=eio` and aborting immediately if `--noenable_rootfs_verification` appears), signs `bootx64.efi` (`sbsign`/`sbverify`), packs/re-signs `vboot` `KERN-A`/`KERN-B` (`RSA-8192` + `SHA-512`), signs both disk image and full OTA payload with **ECDSA P-521** (`.sig`), and emits detached `<image>.offutt.sig.json` (`ML-DSA-87 + Ed25519 + RSA-4096 + SHA-512`).
- `.github/workflows/ci.yml` smoke-tests `scripts/generate-keys.sh --out-dir "$tmp_keys" --bits 4096` on every PR and push to `main`.
- Note that commodity x86_64 UEFI Secure Boot and `vboot` remain RSA firmware checks until vendor UEFI ROMs standardize PQC boot signatures (see [Post-Quantum Cryptography](Post-Quantum-Cryptography)).
