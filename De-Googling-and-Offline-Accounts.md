# De-Googling & Offline Accounts

Pillar 1 severs mandatory cloud accounts, behavioral telemetry, crash upload endpoints, RLZ partner tracking, and Google Omaha servers across both Portage configuration and ChromiumOS `platform2` patches.

## 1. Offline Local TPM2 Accounts (`0001-oobe-local-offline-accounts.patch`)

Upstream ChromiumOS expects Google Gaia OAuth login during Out-of-Box Experience (OOBE) and links `cryptohome` AuthFactors to online account recovery flows.

TitaniumOS patches `src/platform2`:
- **`cryptohome/userdataauth.cc`**:
  - Disables Gaia AuthFactors (`allow_gaia_auth_factors_ = false`) and enforces local AuthFactors (`require_local_auth_factor_ = true`).
  - `IsLocalAccountOnlyMode()` unconditionally returns `true` for non-ephemeral user vaults.
  - User encrypted home directories are derived via local passphrase scrypt + TPM 2.0 PCR sealing without cloud recovery escrow.
- **`login_manager/chrome_setup.cc`**:
  - Passes `--disable-gaia-services`, `--oobe-skip-to-login`, `--login-profile=user`, `--disable-cloud-import`, `--disable-sync`, and `--enable-local-account-creation`.

## 2. Stripping Telemetry, Probes, & Cloud Daemons

### Portage Profile Level (`overlay-amd64-titanium/profiles/base/`)
- **`make.defaults`**: Disables telemetry, cloud, enterprise AD/SMB, cross-device, and peripheral USE flags (`-metrics_uploader -rlz -crash_reporting -google_apis -feedback -chromecast -arc -arcvm -arcpp -featured -ml_service -ondevice_speech -ondevice_text_suggestions -federated_service -kerberos -samba -diagnostics -avahi -zeroconf -hiberman -cros_ec -ec_efs -hammerd -hps -nearby -phonehub -smart_lock -fast_pair -assistant -cellular -modemmanager -fusebox`).
- **`package.mask`**: Masks Google telemetry, experimentation, cloud, enterprise, and auto-mount packages:
  - `missive`, `featured`, `private_computing`, `drivefs`, `ml`, `odml`, `federated-service`
  - `crash-reporter`, `google-breakpad`, `rlz`, `feedback`
  - `authpolicyd`, `smbprovider`, `smbfs`, `oobe_config`, `rmad`, `diagnostics`, `hiberman`
  - `p2p`, `net-dns/avahi`, `sys-fs/rar2fs`, `sys-fs/fuse-zip`, `sys-fs/avfs`, `hammerd`, `hps`, `rgbkbd`, `biod`, `modemmanager`, `hermes`

### `platform2` Runtime & Time Sync (`0003` & `0005` Patches + `chrony-nts.conf`)
- **`0003-disable-telemetry-metrics-rlz.patch`**: Turns `MetricsDaemon::UploadSample()` into a local no-op and disables external `crash_sender` transmission.
- **`0005-degoogle-captive-portal-and-time.patch`**: Disables `shill` captive-portal HTTP/S probing, blocks `cros-disks` archive FUSE auto-mounters, and disables Google HTTPS `tlsdate` probing.
- **`/etc/chrony/chrony.conf` (`chrony-nts.conf`)**: Replaces `tlsdate` with RFC 8915 Network Time Security (`time.cloudflare.com iburst nts`, `nts.netnod.se iburst nts`).

## 3. Pinning `update_engine` to Offutt (`0002-update-engine-offutt-pinning.patch`)

Both `make.defaults`, `titaniumos-offutt-config`, and `0002-update-engine-offutt-pinning.patch` redirect all OS updates strictly to **Offutt**:

- **`/etc/lsb-release` template** (`lsb-release.template`):
  ```ini
  CHROMEOS_RELEASE_APPID={717A4105-A3D6-46E2-9E41-717A41050001}
  CHROMEOS_RELEASE_BOARD=amd64-titanium
  CHROMEOS_RELEASE_NAME=TitaniumOS
  CHROMEOS_RELEASE_TRACK=stable-channel
  CHROMEOS_AUSERVER=https://offutt.ca/service/update2
  CHROMEOS_DEVSERVER=
  ```
- **`/etc/update_engine.conf`**:
  ```ini
  AUSERVER=https://offutt.ca/service/update2
  DEVSERVER=
  APPID={717A4105-A3D6-46E2-9E41-717A41050001}
  BOARD=amd64-titanium
  P2P_ENABLED=false
  ALLOW_HTTP_UPDATES=false
  PUBLIC_KEY_PATH=/usr/share/update_engine/update-payload-key.pub.pem
  OFFUTT_ED25519_PUBKEY_PATH=/usr/share/update_engine/offutt-ed25519.pub
  OFFUTT_MLDSA87_PUBKEY_PATH=/usr/share/update_engine/offutt-mldsa87.pub
  REQUIRE_PQC_HYBRID_SIG=true
  ```
- `update_engine/cros/omaha_request_action.cc` refuses any update URL not prefixed by `https://offutt.ca/`, disables P2P LAN sharing (`disable_p2p_ = true`), enforces hybrid PQC signature verification (`require_pqc_hybrid_sig_ = true`), and strips `machine-id`/hardware serial numbers from Omaha polls.

See the [Offutt Wiki](https://github.com/adpaolucci/Offutt/wiki) for server-side verification details.
