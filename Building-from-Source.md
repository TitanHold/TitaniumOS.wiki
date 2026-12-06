# Building from Source

TitaniumOS layers cleanly on top of an upstream ChromiumOS checkout using `manifests/local_manifest.xml` and `scripts/build-image.sh`.

## Prerequisites

- **Build Host**: Ubuntu 22.04 or 24.04 x86_64, `>= 32 GB` RAM, `>= 200 GB` free NVMe space.
- **Tools**: ChromiumOS `depot_tools` (`repo`, `cros_sdk`), OpenSSL 3.x, Python 3.12+, and `offutt-ctl` built from [`adpaolucci/Offutt`](https://github.com/adpaolucci/Offutt).

## Step 1: Sync ChromiumOS + TitaniumOS Manifest

```bash
mkdir -p chromiumos && cd chromiumos
repo init -u https://chromium.googlesource.com/chromiumos/manifest -b stable
mkdir -p .repo/local_manifests
curl -fsSL https://raw.githubusercontent.com/adpaolucci/TitaniumOS/main/manifests/local_manifest.xml \
  -o .repo/local_manifests/titaniumos.xml
repo sync -j"$(nproc)"
```

`local_manifest.xml` checks out:
- `adpaolucci/TitaniumOS` (`main`) -> `src/overlays/overlay-amd64-titanium-repo`
- `GrapheneOS/hardened_malloc` (`13`) -> `src/third_party/hardened_malloc`

## Step 2: Generate Offline Signing Keys

```bash
./src/overlays/overlay-amd64-titanium-repo/scripts/generate-keys.sh \
  --out-dir ./titaniumos-keys \
  --bits 4096 \
  --offutt-ctl /path/to/offutt-ctl
```

See [Verified Boot & Key Management](Verified-Boot-and-Key-Management) for details on UEFI, `vboot`, and Offutt keys.

## Step 3: Dry-Run or Apply Patch Series

`scripts/apply-patches.sh` reads `patches/chromiumos/SERIES` in order:
1. `src/platform2`: `0001-oobe-local-offline-accounts.patch`
2. `src/platform2`: `0002-update-engine-offutt-pinning.patch`
3. `src/platform2`: `0003-disable-telemetry-metrics-rlz.patch`
4. `src/third_party/chromium/src`: `0004-chromium-vanadium-hardening.patch`
5. `src/platform2`: `0005-degoogle-captive-portal-and-time.patch`

```bash
DRY_RUN=true ./src/overlays/overlay-amd64-titanium-repo/scripts/apply-patches.sh "$(pwd)"
```

## Step 4: Build Verified Image & Sign OTA Payload

`scripts/build-image.sh` executes the 6-stage reproducible pipeline:
1. Links `overlay-amd64-titanium` into `src/overlays/overlay-amd64-titanium`.
2. Applies `patches/chromiumos/SERIES`.
3. Installs public Offutt keys (`update-payload-key.pub.pem`, `offutt-ed25519.pub`, and `offutt-mldsa87.pub`) into `titaniumos-offutt-config/files/` (installed to `/usr/share/update_engine/` by the ebuild).
4. Runs `setup_board`, `build_packages --nowithdebug`, and `build_image --enable_rootfs_verification --noenable_boot_cache base`.
5. Produces `titaniumos-<VERSION>-amd64-titanium.bin` and generates the signed `CrAU` payload (`cros_generate_update_payload`).
6. Optionally publishes the payload directly to an Offutt catalog via `offutt-ctl publish` (signing with RSA, Ed25519, and ML-DSA-87).

```bash
./src/overlays/overlay-amd64-titanium-repo/scripts/build-image.sh \
  --cros-root "$(pwd)" \
  --keys-dir ./titaniumos-keys \
  --version 2026.12.05.0 \
  --channel stable \
  --catalog /var/lib/offutt/catalog.json \
  --storage-dir /var/lib/offutt/payloads
```
