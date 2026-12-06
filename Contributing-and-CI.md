# Contributing & CI

All contributions to `adpaolucci/TitaniumOS` must uphold zero-telemetry invariants, reproducible Portage packaging (`EAPI=7`), and automated compliance checks.

## Automated Repository Verifier (`scripts/verify-repo.py`)

Run before every commit or pull request:

```bash
python3 scripts/verify-repo.py
```

`verify-repo.py` enforces:
1. **Required Structure**: Presence of license, docs (including `docs/EXCLUSIONS.md`, `docs/PQC.md`, and `docs/UPDATES_AND_PATCHING.md`), GN args, and all 5 ordered patches in `patches/chromiumos/SERIES`.
2. **Chromium & VM Policies**: Valid JSON in `titaniumos-hardening.json` and `vm-hardening.json`, asserting strict defaults (`DefaultJavaScriptJitSetting == 2`, `ExtensionInstallBlocklist == ["*"]`, `PrintingEnabled is False`, `VideoCaptureAllowed is False`, `ExternalStorageDisabled is True`, `MetricsReportingEnabled is False`, `SyncDisabled is True`, `SitePerProcess is True`, `crosvm.enable_gpu_virgl is False`, `crosvm.enable_usb_passthrough is False`).
3. **Chromium GN Args**: Verifies `gn/chromium-titanium.args` sets `pdf_enable_v8 = false`, `pdf_enable_xfa = false`, `enable_nacl = false`, `enable_printing = false`, `enable_captive_portal_detection = false`, `enable_nearby_sharing = false`, and `use_kerberos = false`.
4. **Manifest Integrity**: Valid XML in `manifests/local_manifest.xml` referencing `TitaniumOS` and `hardened_malloc`.
5. **Kconfig Consistency**: Zero duplicate/contradictory keys in `kernel/configs/titaniumos-amd64-hardening.config`, verifying mandatory `=y` protections (`CONFIG_CFI_CLANG`, `CONFIG_USER_NS`, `CONFIG_SECCOMP_FILTER`, `CONFIG_DM_VERITY_VERIFY_ROOTHASH_SIG`, etc.) and mandatory disabled interfaces (`CONFIG_IA32_EMULATION`, `CONFIG_COMPAT`, `CONFIG_STAGING`, `CONFIG_DEBUG_FS`, `CONFIG_KPROBES`, `CONFIG_FTRACE`, `CONFIG_X86_MSR`, `CONFIG_NTFS3_FS`, `CONFIG_CIFS`, `CONFIG_BT`, `CONFIG_USB4`, `CONFIG_USB_VIDEO_CLASS`, `CONFIG_DEVMEM`, `CONFIG_KEXEC`, `CONFIG_IO_URING`, `CONFIG_USERFAULTFD`).
6. **Package Masks & Appliance Profile**: Ensures `profiles/base/package.mask` includes telemetry/cloud/Tier-2 exclusions (`missive`, `featured`, `private_computing`, `drivefs`, `hiberman`, `p2p`, `avahi`, `bluez`, `cups`, `cros-camera`) and verifies `profiles/appliance/{parent,make.defaults,package.mask}`.
7. **Script Syntax**: `bash -n` / `sh -n` syntax validation across all shell scripts and wrappers.
8. **Zero-Google / Offutt Pinning**: Validates `lsb-release.template` against `https://offutt.ca/service/update2` and `{717A4105-A3D6-46E2-9E41-717A41050001}` and scans `overlay-amd64-titanium/` to forbid upstream Google Omaha, captive-portal, or telemetry endpoints.
9. **Firewall Rules**: Verifies `titaniumos-firewall.nft` uses `policy drop` on `input` and blocks guest RFC1918/link-local ranges.
10. **PQC Defenses (`check_pqc_defenses`)**: Verifies `docs/PQC.md`, `"PostQuantumKeyAgreementEnabled": true` & `"SSLVersionMin": "tls1.2"` in `titaniumos-hardening.json`, `--enable-features=EncryptedClientHello` in `chrome_dev.conf`, kernel `CONFIG_CRYPTO_{SHA512,SHA3,AES,XTS,CHACHA20POLY1305}=y` plus disabled legacy `MD4`/`DES`/`3DES`/`BLOWFISH`/`CAST5/6`/`ARC4`, `OFFUTT_MLDSA87_PUBKEY_PATH` + `REQUIRE_PQC_HYBRID_SIG=true` in `update_engine.conf`, and `kOffuttCatalogMlDsa87KeyPath` / `require_pqc_hybrid_sig_` in `0002-update-engine-offutt-pinning.patch`.

## GitHub Actions CI (`.github/workflows/ci.yml`)

GitHub Actions uses `actions/checkout@v7` (required because this repository uses the SHA-256 Git object format), runs `python3 scripts/verify-repo.py`, and smoke-tests `scripts/generate-keys.sh --bits 2048` in a temporary directory.

## Security Disclosures

Report unpatched vulnerabilities privately via GitHub Security Advisories on [`adpaolucci/TitaniumOS`](https://github.com/adpaolucci/TitaniumOS/security) (or [`adpaolucci/Offutt`](https://github.com/adpaolucci/Offutt/security) for update server/protocol bugs).
