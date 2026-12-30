# Consentrix Google Tag Manager Community Template

The **Consentrix Consent Mode** template (v2.2) provides the native Google Tag Manager consent API bridge for [Consentrix](https://consentrix.org). It sets Google Consent Mode v2 defaults during GTM’s earliest consent lifecycle event (`Consent Initialization — All Pages`), supports per-region geofencing defaults, optionally loads the Consentrix SDK directly via GTM’s governed `injectScript` API, restores returning visitors’ saved preferences from the `consentrix_categories` cookie, and translates each `consentrix_consent_update` event into native `updateConsentState` calls.

> Documentation: [https://consentrix.org/docs/gtm-consent-mode-template-installation/](https://consentrix.org/docs/gtm-consent-mode-template-installation/)

## Key Capabilities (v2.2)

- **Google Consent Mode v2 Defaults & Updates** — Sets `analytics_storage`, `ad_storage`, `ad_user_data`, `ad_personalization`, `functionality_storage`, `personalization_storage`, and `security_storage` (`granted` by default) with configurable `wait_for_update` (default `500 ms`).
- **Google CMP Developer ID** — Automatically emits `developer_id.GdMTFjYz` on every execution path.
- **Regional Consent Defaults (Geofencing)** — Optional `SIMPLE_TABLE` of ISO 3166-1 / ISO 3166-2 region codes (`US-CA`, `US-CO`, `GB`, `DE`, etc.) with per-region default overrides, automatically synced from your Consentrix domain geofencing rules when using 1-Click Auto-Configure.
- **Saved-Consent Restore** — Reads the first-party `consentrix_categories` cookie on returning visits so Google tags receive the visitor's saved preferences immediately without waiting for a banner click.
- **Optional Governed SDK Injection (`injectScript`)** — Can load the Consentrix SDK (`https://api.consentrix.org/api/v1/sdk/loader.js?key=...`) directly from the template, removing the need for a separate Custom HTML SDK Loader tag. Skipped automatically when the Consentrix WordPress plugin or `<head>` script is already active.
- **Optional Advanced Google Signals** — Configurable `url_passthrough` and `ads_data_redaction`.
- **Optional IAB TCF 2.4 Support** — Optional toggle that sets `window.gtag_enable_tcf_support = true` (off by default; enable when IAB TCF 2.4 is active on your Consentrix domain).
- **Optional Microsoft UET & Clarity Consent Mode** — Optional toggle that forwards consent defaults and updates to `window.uetq` and `window.clarity`.

## Installation

### Option A — 1-Click Auto-Configure (Recommended)
Connect your GTM container inside the Consentrix dashboard (**Domain → Settings → Google Tag Manager**) and click **Auto-Configure & Fix GTM**. Consentrix automatically imports this template, creates the **Consentrix — Consent Mode** default and update tags, syncs your regional geofencing rules, and configures Additional Consent Checks on your Google and marketing tags.

### Option B — Manual Import
Import `template.tpl` through **Templates → Tag Templates → New → Import**, review the permission summary, and save the template. Create two tag instances:

| Tag | Template command | Trigger | Purpose |
|---|---|---|---|
| Consentrix — Denied Defaults | Set denied defaults (default) | Consent Initialization — All Pages | Emits global + regional Consent Mode v2 defaults, restores saved consent if present, and optionally injects the Consentrix SDK. |
| Consentrix — Consent Update | Update from `consentrix_consent_update` | Custom Event: `consentrix_consent_update` | Maps Consentrix category booleans to native `updateConsentState` (and optional Microsoft UET/Clarity) calls within the same event cycle. |

## Category-to-Signal Mapping

| Consentrix event field | Google Consent Mode v2 signal |
|---|---|
| `consentrix_analytics` | `analytics_storage` |
| `consentrix_marketing` | `ad_storage`, `ad_user_data`, `ad_personalization` |
| `consentrix_functional` | `functionality_storage` |
| `consentrix_personalization` | `personalization_storage` |
| Constant | `security_storage=granted` |

## Permissions

| Permission | Scope |
|---|---|
| Access consent state | The seven Google Consent Mode v2 signals (read/write). |
| Read data layer | `consentrix_analytics`, `consentrix_marketing`, `consentrix_functional`, `consentrix_personalization`. |
| Write data layer / Globals | `dataLayer`, `gtag_enable_tcf_support`, `uetq`, `clarity` (used only when the corresponding optional toggle is enabled). |
| Read cookies | `consentrix_categories` first-party cookie only. |
| Inject scripts | `https://api.consentrix.org/api/v1/sdk/*` and `https://staging-api.consentrix.org/api/v1/sdk/*` (used only when **Load Consentrix SDK** is enabled). |
