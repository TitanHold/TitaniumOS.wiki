# Building from Source

TitaniumOS layers cleanly on top of an upstream ChromiumOS checkout using `manifests/local_manifest.xml` (or `scripts/bootstrap-gcp.sh`) and `scripts/build-image.sh`.

## Prerequisites

- **Build Host**: Ubuntu 22.04 or 24.04 x86_64, `>= 32 GB` RAM, `>= 200 GB` free NVMe space.
- **Tools**: ChromiumOS `depot_tools` (`repo`, `cros_sdk`), OpenSSL 3.5+, OpenSSH (`ssh-keygen`), `sbsign`/`sbverify` (`sbsigntool`), `efitools` (for UEFI `.esl`/`.auth`), Python 3.12+, and `offutt-ctl` built from [`TitanHold/Offutt`](https://github.com/TitanHold/Offutt).

## Step 1: Sync ChromiumOS + TitaniumOS Manifest

```bash
mkdir -p chromiumos && cd chromiumos
repo init -u https://chromium.googlesource.com/chromiumos/manifest -b stable
mkdir -p .repo/local_manifests
curl -fsSL https://raw.githubusercontent.com/TitanHold/TitaniumOS/main/manifests/local_manifest.xml \
  -o .repo/local_manifests/titaniumos.xml
repo sync -j"$(nproc)"
```

`local_manifest.xml` checks out:
- `TitanHold/TitaniumOS` (`main`) -> `src/overlays/overlay-amd64-titanium-repo`
- `GrapheneOS/hardened_malloc` (`refs/tags/13`) -> `src/third_party/hardened_malloc`

> [!WARNING]
> **SHA-256 `git-repo` Compatibility Caveat:** `TitanHold/TitaniumOS` uses `extensions.objectformat=sha256`. Older `git-repo` clients initialize bare mirrors as SHA-1 by default and fail with `fatal: mismatched algorithms: client sha1; server sha256`. If `repo sync` hits that error, remove `local_manifests/titaniumos.xml` during `repo sync` and clone `TitanHold/TitaniumOS` directly into `src/overlays/overlay-amd64-titanium-repo` and `GrapheneOS/hardened_malloc` (`refs/tags/13`) into `src/third_party/hardened_malloc` (as automated in `scripts/bootstrap-gcp.sh`).

## Step 2: Generate & Encrypt Offline Signing Keys

```bash
./src/overlays/overlay-amd64-titanium-repo/scripts/generate-keys.sh \
  --out-dir ./titaniumos-keys \
  --bits 4096 \
  --vboot-root-bits 8192 \
  --offutt-ctl /path/to/offutt-ctl

# Encrypt private keys at rest (PKCS#8 scrypt + AES-256 in /dev/shm tmpfs & OpenSSH bcrypt)
./src/overlays/overlay-amd64-titanium-repo/scripts/encrypt-keys.sh ./titaniumos-keys
```

See [Verified Boot & Key Management](Verified-Boot-and-Key-Management) for details on UEFI `.crt`/`.der`/`.esl`/`.auth`, `vboot`, OpenSSH ECDSA P-521, and Offutt keys.

## Step 3: Dry-Run or Apply Patch Series

`scripts/apply-patches.sh` reads `patches/chromiumos/SERIES` in order across 12 patches (`0001`–`0012`):
1. `src/platform2`: `0001-oobe-local-offline-accounts.patch`
2. `src/platform2`: `0002-update-engine-offutt-pinning.patch`
3. `src/platform2`: `0003-disable-telemetry-metrics-rlz.patch`
4. `src/third_party/chromium/src`: `0004-chromium-vanadium-hardening.patch` *(optional when building without a full Chromium checkout)*
5. `src/platform2`: `0005-degoogle-captive-portal-and-time.patch`
6. `src/platform/minigbm`: `0006-minigbm-hyperv-simpledrm.patch`
7. `src/third_party/mesa-reven`: `0007-mesa-reven-dmabuf-mmap.patch`
8. `src/platform2`: `0008-titaniumos-autologin-session.patch`
9. `src/platform2`: `0009-cros-disks-optional-smbfs-helper.patch`
10. `src/platform2`: `0010-vm-tools-concierge-hardening.patch`
11. `src/platform/vboot_reference`: `0011-vboot-tpm2-uefi-nvread-authread.patch`
12. `src/platform2`: `0012-libhwsec-tpm2-uefi-current-user-pcr11.patch`

```bash
DRY_RUN=true ./src/overlays/overlay-amd64-titanium-repo/scripts/apply-patches.sh "$(pwd)"
```

## Step 4: Build Verified Image & Sign OTA Payload

`scripts/build-image.sh` executes a 6-stage reproducible pipeline:
1. Creates a relative symlink `src/overlays/overlay-amd64-titanium` -> `overlay-amd64-titanium` and validates `--profile <base|appliance|dev-autologin>` (default `base`).
2. Runs `scripts/apply-patches.sh` across `patches/chromiumos/SERIES`.
3. Stages public Offutt keys (`update-payload-key.pub.pem`, `offutt-ed25519.pub`, `offutt-mldsa87.pub`), kernel hardening + hardware configs (`titaniumos-amd64-hardening.config` + `titaniumos-amd64-hardware.config`, plus `titaniumos-hyperv.config` when `--hyperv` is set), kernel patches (`kernel/patches/*.patch`), GN args (`gn/chromium-titanium.args`), and `kernel/cmdline-hardening.txt` (`--hyperv` omits `iommu=force` and appends `console=ttyS0,115200n8`).
4. Inside `cros_sdk`, runs `setup_board`, `cros workon` for patched packages, `cros build-packages`, standalone `--nodeps` rebuilds for dirty `platform2`/`minigbm`/`vboot_reference`/`mesa-reven` trees, and `cros build-image --enable-rootfs-verification base` (rejecting `--noenable_rootfs_verification` unconditionally).
5. Signs `bootx64.efi` (`sbsign`/`sbverify`), packs `vboot` RSA-8192 (`root_key`) / RSA-4096 (`kernel_data_key`) SHA-512 keys and re-signs `KERN-A`/`KERN-B` enforcing `dm_verity.error_behavior=eio`, generates the signed `CrAU` payload (`cros_generate_update_payload` + `delta_generator`), signs both `titaniumos-<VERSION>-amd64-titanium.bin` and `titaniumos-<VERSION>-full.bin` with OpenSSH ECDSA P-521 (`.sig`), and emits `<image>.offutt.sig.json` via `offutt-ctl sign-payload`.
6. Optionally publishes the signed full payload into an Offutt `catalog.json` via `offutt-ctl publish`.

```bash
./src/overlays/overlay-amd64-titanium-repo/scripts/build-image.sh \
  --cros-root "$(pwd)" \
  --keys-dir ./titaniumos-keys \
  --profile base \
  --version 2026.12.08.1 \
  --channel stable \
  --catalog /var/lib/offutt/catalog.json \
  --storage-dir /var/lib/offutt/payloads
```

Pass `TITANIUMOS_KEY_PASSPHRASE_FD` or `TITANIUMOS_KEY_PASSPHRASE_FILE` when signing with `encrypt-keys.sh`-protected keys. For Hyper-V Gen 2 VM testing, pass `--hyperv` (and `--profile dev-autologin` only in non-production headless CI); `scripts/gcp/package-build-archive.sh --with-vhdx` exports a verified dynamic VHDX (`.vhdx.zst`) alongside `SHA512SUMS.txt`.
