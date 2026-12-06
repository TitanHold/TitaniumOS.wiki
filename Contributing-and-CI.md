# Contributing & CI

All contributions to `adpaolucci/TitaniumOS` must uphold zero-telemetry invariants, reproducible Portage packaging (`EAPI=7`), and automated compliance checks.

## Automated Repository Verifier (`scripts/verify-repo.py`)

Run before every commit or pull request:

```bash
python3 scripts/verify-repo.py
```

`verify-repo.py` enforces:
1. **Required Structure**: Presence of license, docs, GN args, and all 4 ordered patches in `patches/chromiumos/SERIES`.
2. **Chromium & VM Policies**: Valid JSON in `titaniumos-hardening.json` and `vm-hardening.json`, asserting strict defaults (`DefaultJavaScriptJitSetting == 2`, `MetricsReportingEnabled is False`, `SyncDisabled is True`, `SitePerProcess is True`, `crosvm.enable_gpu_virgl is False`, `crosvm.enable_usb_passthrough is False`).
3. **Manifest Integrity**: Valid XML in `manifests/local_manifest.xml` referencing `TitaniumOS` and `hardened_malloc`.
4. **Kconfig Consistency**: Zero duplicate/contradictory keys in `kernel/configs/titaniumos-amd64-hardening.config`, verifying mandatory `=y` protections (`CONFIG_CFI_CLANG`, `CONFIG_DM_VERITY_VERIFY_ROOTHASH_SIG`, etc.) and mandatory disabled interfaces (`CONFIG_DEVMEM`, `CONFIG_KEXEC`, `CONFIG_IO_URING`, `CONFIG_USERFAULTFD`).
5. **Script Syntax**: `bash -n` / `sh -n` syntax validation across all shell scripts and wrappers.
6. **Zero-Google / Offutt Pinning**: Validates `lsb-release.template` against `https://offutt.titaniumos.org/service/update2` and `{717A4105-A3D6-46E2-9E41-717A41050001}` and scans `overlay-amd64-titanium/` to forbid upstream Google Omaha or telemetry endpoints.
7. **Firewall Rules**: Verifies `titaniumos-firewall.nft` uses `policy drop` on `input` and blocks guest RFC1918/link-local ranges.

## GitHub Actions CI (`.github/workflows/ci.yml`)

GitHub Actions uses `actions/checkout@v7` (required because this repository uses the SHA-256 Git object format), runs `python3 scripts/verify-repo.py`, and smoke-tests `scripts/generate-keys.sh --bits 2048` in a temporary directory.

## Security Disclosures

Report unpatched vulnerabilities privately via GitHub Security Advisories on [`adpaolucci/TitaniumOS`](https://github.com/adpaolucci/TitaniumOS/security) (or [`adpaolucci/Offutt`](https://github.com/adpaolucci/Offutt/security) for update server/protocol bugs).
