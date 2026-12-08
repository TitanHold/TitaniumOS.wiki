# Hardened Chromium Browser

Pillar 3 models TitaniumOS's Chromium configuration directly after **GrapheneOS Vanadium** through build-time GN arguments, non-overlapping enterprise managed policy drop-ins, unconditional runtime command-line flags, fail-closed ABI stubs, and upstream source patches.

## 1. Compile-Time GN Flags (`gn/chromium-titanium.args`)

Applied when compiling `chromeos-base/chromeos-chrome` from source:

- **Memory Safety & Control-Flow Integrity**:
  - `is_official_build = true`, `is_cfi = true`, `use_cfi_cast = true`, `use_cfi_icall = true`, `use_thin_lto = true`
  - `use_partition_alloc = true`, `use_partition_alloc_as_malloc = true`, `enable_backup_ref_ptr_support = true` (MiraclePtr)
  - `use_seccomp_bpf = true`
- **De-Googling & Attack Surface Reduction**:
  - `google_api_key = ""`, `google_default_client_id = ""`, `google_default_client_secret = ""`, `use_official_google_api_keys = false`, `safe_browsing_mode = 0`
  - `enable_reporting = false`, `enable_crash_dialog = false`, `enable_rlz = false`, `enable_mdns = false`, `enable_remoting = false`, `enable_hangout_services_extension = false`, `enable_widevine = false`, `proprietary_codecs = false`, `ffmpeg_branding = "Chromium"`, `enable_captive_portal_detection = false`
  - **High-CVE Subsystems Dropped**: `pdf_enable_v8 = false`, `pdf_enable_xfa = false`, `enable_nacl = false`, `enable_plugins = false`, `enable_ppapi = false`, `enable_assistant = false`, `enable_cros_libassistant = false`, `enable_soda = false`, `enable_speech_service = false`, `enable_web_speech = false`, `enable_nearby_sharing = false`, `enable_phonehub = false`, `enable_fast_pair = false`, `enable_smart_lock = false`, `enable_service_discovery = false`, `enable_dial_discovery = false`, `enable_cast_receiver = false`, `enable_vr = false`, `enable_openxr = false`, `enable_background_mode = false`, `enable_background_contents = false`, `enable_supervised_users = false`, `use_kerberos = false`, `enable_printing = false`, `enable_print_preview = false`, `use_cups = false`

## 2. Managed Policies (`/etc/chromium/policies/managed/`)

Two drop-in JSON policies with zero overlapping keys govern Ash-Chrome:

### Security Hardening (`titaniumos-hardening.json`)

| Policy Key | Enforced Value | Purpose |
| :--- | :--- | :--- |
| `DefaultJavaScriptJitSetting` | `2` (Block) | Disables V8 JIT compiler globally by default (users can enable per-site). |
| `ExtensionInstallBlocklist` | `["*"]` | Blocks browser extensions by default (matching Vanadium; explicit allowlist supported). |
| `SitePerProcess` | `true` | Dedicated renderer process per origin across all sites. |
| `HttpsOnlyMode` | `"force_enabled"` | Upgrades and warns before plaintext HTTP navigation. |
| `DnsOverHttpsMode` / `DnsOverHttpsTemplates` | `"secure"` / `https://dns.quad9.net/dns-query` | Encrypts browser DNS lookups without falling back to plaintext ISP DNS. |
| `PostQuantumKeyAgreementEnabled` / `SSLVersionMin` | `true` / `"tls1.2"` | Forces hybrid TLS 1.3 `X25519MLKEM768` post-quantum key exchange and blocks legacy TLS 1.0/1.1 downgrades. |
| `WebRtcIPHandling` | `"disable_non_proxied_udp"` | Prevents leaking local LAN / VPN interface IPs over WebRTC ICE. |
| `Disable3DAPIs` | `true` | Disables WebGL / 3D GPU shader exposure in untrusted web content. |
| `DefaultWebBluetoothGuardSetting`, `WebUsb`, `Serial`, `Hid` | `2` (Block) | Blocks silent hardware device enumeration/access. |
| `DefaultGeolocationSetting`, `DefaultSensorsSetting`, `FileSystemRead/Write`, `DefaultPopupsSetting`, `DefaultNotificationsSetting` | `2` (Block) | Denies sensor, location, notification, popup, and local file handle prompts by default. |
| `PrintingEnabled`, `VideoCaptureAllowed`, `AudioCaptureAllowed`, `ExternalStorageDisabled` | `false` / `true` | Disables printing/CUPS, webcam/mic capture, and external storage access by default. |
| `DriveDisabled`, `ArcEnabled`, `GoogleSearchSidePanelEnabled`, `LensOverlaySettings`, `GenAiDefaultSettings`, `HelpMeWriteSettings` | `true` / `false` / `1` / `2` | Strips Google Drive, ARC/Android, Google Search side panel, Lens overlay, GenAI, and HelpMeWrite surfaces. |
| `BlockThirdPartyCookies` | `true` | Prevents cross-site cookie tracking. |
| `PrivacySandbox*` (`Prompt`, `AdMeasurement`, `AdTopics`, `SiteEnabledAds`) | `false` | Disables all Privacy Sandbox ad measurement and Topics APIs. |
| `BrowserSignin` / `SyncDisabled` | `0` / `true` | Disables browser sign-in and Google Sync. |
| `MetricsReportingEnabled`, `CloudReportingEnabled`, `FeedbackAllowed`, `SearchSuggestEnabled`, `NearbyShareAllowed`, `PhoneHubAllowed`, `AssistantEnabled` | `false` | Eliminates telemetry, search suggestions, cross-device bridges, and Assistant pings. |
| `AllowScreenLock`, `ChromeOsLockOnIdleSuspend` | `true` | Enforces screen locking and lock-on-suspend in production profiles. |

### Branding & Offline Start Page (`titaniumos-branding.json`)

Installed by `chromeos-base/titaniumos-branding`:
- `NewTabPageLocation`, `HomepageLocation`, `RestoreOnStartupURLs`: `file:///usr/share/chromeos-assets/titaniumos/start/index.html` (`RestoreOnStartup: 4`, `HomepageIsNewTabPage: false`, `ShowHomeButton: true`).
- `DefaultSearchProviderEnabled: true`, `DefaultSearchProviderName: "DuckDuckGo"`, `DefaultSearchProviderKeyword: "ddg"`, `DefaultSearchProviderSearchURL: "https://duckduckgo.com/?q={searchTerms}"`.

## 3. Runtime Flags, `0008`, & Prebuilt Compatibility

Installed in `/etc/chrome_dev.conf` by `chromeos-base/titaniumos-browser-policy` and injected unconditionally into `login_manager/chrome_setup.cc` (`AddUiFlags()` & `CreateDirectories()`) by `0008-titaniumos-autologin-session.patch` (even in release images built from prebuilt `chromeos-chrome` binpkgs):

```text
--site-per-process
--disable-background-networking
--disable-component-update
--disable-breakpad
--disable-domain-reliability
--disable-client-side-phishing-detection
--disable-field-trial-config
--disable-sync
--disable-gaia-services
--oobe-skip-postlogin
--disable-webgl
--disable-webgl2
--disable-print-preview
--disable-speech-api
--disable-speech-synthesis-api
--disable-captive-portal-bypass-proxy
--no-pings
--no-report-upload
--enforce-webrtc-ip-permission-check
--enable-strict-mixed-content-checking
--enable-strict-powerful-feature-restrictions
--enable-features=EncryptedClientHello
--disable-features=AutofillServerCommunication,InterestFeedContentSuggestions,OptimizationHints,MediaRouter,NetworkTimeServiceQuerying,PrivacySandboxSettings4,TopicsAPI,Fledge,BrowsingTopics,AttributionReportingCrossAppWeb,WebGPU,NearbySharing,PhoneHub,SmartLock,FastPair,Assistant,CaptivePortalDetection,PdfXfaForms,CastMediaRouteProvider,DialMediaRouteProvider
```

`0008` also sets `GOOGLE_API_KEY`, `GOOGLE_DEFAULT_CLIENT_ID`, and `GOOGLE_DEFAULT_CLIENT_SECRET` to `"titaniumos-offline"` to suppress the missing-API-keys infobar, passes `--force-show-cursor` for virtualized/dumb-DRM scanout, and works alongside:
- `chromeos-base/titaniumos-cups-stub`: Fail-closed `libcups.so.2` ABI stub satisfying prebuilt `chromeos-chrome` `DT_NEEDED: libcups.so.2` while `net-print/cups` stays masked.
- `chromeos-base/featured`: Library-only `libfeatures.so` / `libfeatures_c.so` C++ ABI override with `/sbin/featured`, Upstart jobs, and D-Bus activation stripped.
- `rebrand_chrome_paks.py`: Patches DataPack v5 strings in `en-US.pak`/`en-GB.pak` and target SVG icons in `resources.pak` (including `<g id="google-g">` in `rid=28698`) while preserving upstream copyright/license attributions.

## 4. Upstream Site-Isolation Patch (`0004-chromium-vanadium-hardening.patch`)

Applies to `src/third_party/chromium/src` (optional when building without a local Chromium checkout):
- Updates `ChromeContentBrowserClient::DoesSiteRequireDedicatedProcess()` in `chrome/browser/chrome_content_browser_client.cc` to unconditionally return `true`, enforcing dedicated renderer processes per site regardless of memory heuristics. (Default-block settings for JS JIT, sensors, WebUSB, WebBluetooth, and Serial are enforced via `/etc/chromium/policies/managed/titaniumos-hardening.json`.)
