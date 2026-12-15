# Contributing & CI

All contributions to `TitanHold/TitaniumOS` must uphold zero-telemetry invariants, reproducible Portage packaging (`EAPI=7`), LF + BOM-free UTF-8 encoding on Linux/Markdown files (BOM-free UTF-8 on `.ps1` scripts), Portage `-rN` revision bumps when editing package payloads inside `overlay-amd64-titanium/`, and automated compliance checks.

## Automated Repository Verifier (`scripts/verify-repo.py`)

Run directly or via the unified test runner before every commit or pull request:

```bash
python3 scripts/verify-repo.py
```

`verify-repo.py` enforces:
1. **Required Structure**: Presence of license, docs (`ARCHITECTURE.md`, `THREAT_MODEL.md`, `HARDENING.md`, `BUILDING.md`, `EXCLUSIONS.md`, `PQC.md`, `UPDATES_AND_PATCHING.md`), GN args, branding/autologin helpers, and ordered patches in `patches/chromiumos/SERIES`.
2. **Chromium & VM Policies**: Valid JSON in `titaniumos-hardening.json` and `vm-hardening.json`, asserting strict defaults (`DefaultJavaScriptJitSetting == 2`, `ExtensionInstallBlocklist == ["*"]`, `PrintingEnabled is False`, `VideoCaptureAllowed is False`, `ExternalStorageDisabled is True`, `MetricsReportingEnabled is False`, `SyncDisabled is True`, `SitePerProcess is True`, `crosvm.enable_gpu_virgl is False`, `crosvm.enable_usb_passthrough is False`).
3. **Chromium GN Args**: Verifies `gn/chromium-titanium.args` sets `pdf_enable_v8 = false`, `pdf_enable_xfa = false`, `enable_nacl = false`, `enable_printing = false`, `enable_captive_portal_detection = false`, `enable_nearby_sharing = false`, and `use_kerberos = false`.
4. **Manifest Integrity**: Valid XML in `manifests/local_manifest.xml` referencing `TitaniumOS` and `hardened_malloc`.
5. **Kconfig Consistency**: Zero duplicate/contradictory keys in `kernel/configs/titaniumos-amd64-hardening.config`, verifying mandatory `=y` protections (`CONFIG_CFI_CLANG`, `CONFIG_USER_NS`, `CONFIG_SECCOMP_FILTER`, `CONFIG_DM_VERITY_VERIFY_ROOTHASH_SIG`, etc.) and mandatory disabled interfaces (`CONFIG_IA32_EMULATION`, `CONFIG_COMPAT`, `CONFIG_STAGING`, `CONFIG_DEBUG_FS`, `CONFIG_KPROBES`, `CONFIG_FTRACE`, `CONFIG_X86_MSR`, `CONFIG_NTFS3_FS`, `CONFIG_CIFS`, `CONFIG_BT`, `CONFIG_USB4`, `CONFIG_USB_VIDEO_CLASS`, `CONFIG_DEVMEM`, `CONFIG_KEXEC`, `CONFIG_IO_URING`, `CONFIG_USERFAULTFD`).
6. **Package Masks, Overrides, & Profiles**: Ensures `profiles/base/package.mask` includes telemetry/cloud/Tier-2 exclusions (`missive`, `private_computing`, `drivefs`, `hiberman`, `p2p`, `avahi`, `bluez`, `cups`, `cros-camera`, `tlsdate`), verifies `chromeos-base/featured` installs `libfeatures.so` without `/sbin/featured` or `featured.conf`, verifies `profiles/base` prohibits `tpm_insecure_fallback`, verifies `profiles/appliance` (`-containers`, `-crosvm_strict_isolation`), and verifies `profiles/dev-autologin` (`titaniumos_autologin`, `tpm_insecure_fallback`).
7. **Script & Upstart Syntax**: `bash -n` / `sh -n` syntax validation across shell scripts and `dash -n` across all Upstart `.conf`/`.override` blocks.
8. **Zero-Google / Offutt Pinning**: Validates `lsb-release.template` against `https://offutt.ca/service/update2` and `{717A4105-A3D6-46E2-9E41-717A41050001}` and scans `overlay-amd64-titanium/` to forbid upstream Google Omaha, captive-portal, or telemetry endpoints.
9. **Firewall Rules**: Verifies `titaniumos-firewall.nft` uses `policy drop` on `input` and blocks guest RFC1918/link-local ranges.
10. **PQC Defenses & Signing Key Strength**: Verifies `docs/PQC.md`, `"PostQuantumKeyAgreementEnabled": true` & `"SSLVersionMin": "tls1.2"`, `EncryptedClientHello`, kernel 256-bit crypto hygiene + `CONFIG_MODULE_SIG_SHA512=y` / `CONFIG_MODULE_SIG_FORCE=y`, `/etc/titaniumos/update_engine.conf` (`OFFUTT_MLDSA87_PUBKEY_PATH`, `REQUIRE_PQC_HYBRID_SIG=true`), `0002-update-engine-offutt-pinning.patch`, `generate-keys.sh` (`RSA_BITS="4096"`, `VBOOT_ROOT_BITS="8192"`, `futility create --hash_alg 3`, ECDSA P-521, RSA-2048 prohibited), `encrypt-keys.sh`, `build-image.sh` (`sbsign`/`sbverify`/`futility vbutil_kernel`/`ssh-keygen -Y sign`/`verify`), `.github/workflows/ci.yml` (`--bits 4096`), and `kernel/cmdline-hardening.txt` (`dm_verity.error_behavior=eio`).

## Unified Tier 1 + Tier 2 Test & Fuzz Suite (`scripts/run-tests.sh`)

```bash
bash scripts/run-tests.sh --strict --fuzz-seconds 20
```

`run-tests.sh --strict` runs four stages and fails if any CI dependency (`python3`, `pytest`, `shellcheck`, `nft`, `clang`, `clang++`, `gcc`, `g++`, `jq`, `zstd`, `rsvg-convert`, `openssl`, `ssh-keygen`, `PIL`, `hypothesis`, `<openssl/evp.h>`) is missing:
1. `scripts/verify-repo.py`
2. Tier 1 unit & contract tests (`pytest -v tests/unit`: firewall/static, policies/branding, DataPack v5 rebranding, scripts/net, shell behaviors, and `test_upstream_monitor.py` validating `upstream-sources.json`, `hardware-baseline.json`, and `upstream-monitor.yml`)
3. Tier 2 Python property & fuzz tests (`tests/fuzz/fuzz_datapack_v5.py`, `tests/fuzz/fuzz_rebrand_text.py`)
4. Tier 2 C/C++ ASan + UBSan standalone harnesses + native `clang` libFuzzer runs (`fuzz_hyperv_mouse`, `fuzz_hyperv_cursor`, `fuzz_cups_stub`, `fuzz_offutt_pqc`)

## GitHub Actions CI & Upstream Monitoring

- **`.github/workflows/ci.yml`**: Uses `actions/checkout@v7` (required for this repository's SHA-256 Git object format), validates all `.ps1` files via PowerShell `Parser::ParseFile` (`ParseErrors=0`, BOM-free UTF-8), executes `bash scripts/run-tests.sh --strict --fuzz-seconds 20`, and smoke-tests `bash scripts/generate-keys.sh --out-dir "$tmp_keys" --bits 4096`.
- **`.github/workflows/upstream-monitor.yml`**: Daily scheduled + `workflow_dispatch` monitor (`permissions: contents: read`) that validates `scripts/upstream-sources.json` and `scripts/hardware-baseline.json`, polls active ChromiumOS/hardware upstreams and CVE feeds, filters out disabled kernel prefixes, and tags hardware-baseline hits with `[HW-BASELINE]`.

## Security Disclosures

Report unpatched vulnerabilities privately through any of the official TitanHold security channels (initial acknowledgement within **72 hours**):

1. **GitHub Private Vulnerability Reporting** on [`TitanHold/TitaniumOS`](https://github.com/TitanHold/TitaniumOS/security/advisories/new) (or [`TitanHold/Offutt`](https://github.com/TitanHold/Offutt/security/advisories/new) for update server/protocol issues).
2. **Email:** `security@titanhold.ca` (see [SECURITY.md](https://github.com/TitanHold/TitaniumOS/blob/main/SECURITY.md)).
3. **Encrypted Messaging:** `+1 (437) 332-1211` via **Telegram (`TitanHoldCA`)** or **Signal**.
