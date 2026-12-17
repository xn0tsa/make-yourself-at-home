# Findings — Govee Home Platform (37 findings + 1 safety issue)

Every entry below is marked **Resolved** in Govee's remediation tracker of December 14, 2026. Two fixes were re-tested by me after deployment (noted); the others are taken on Govee's written status.

Severity: **MAX** (maximal critical), **CRIT**, **HIGH**, **MED**, **LOW**, **INFO**.
Roots: **#1** (token forgery), **#2** (password reset), **#3** (OAuth linkage code). "Root" names the finding that unlocks the entry; "—" means it stood alone.

This table describes each issue and its impact. It deliberately carries no interface paths, parameters, request samples, keys or code.

## Account

| # | Sev | Finding | Root | Status |
|---|-----|---------|------|--------|
| 1 | MAX | Universal token forgery: every access token was signed with a hard-coded secret embedded in the app. Account IDs are sequential, so a forged token authenticated as any user — and an ID that did not exist was auto-provisioned as a fresh account | — | Resolved — fix deployed 2026-11-05, **verified by me 2026-11-15** · **CVE-2026-127225** |
| 2 | MAX | Password reset without attempt lockout: 4-digit code, no throttling on wrong attempts — 9,801 consecutive wrong codes accepted in a controlled test on my own account | — | Resolved — **verified by me 2026-12-01** (the third consecutive wrong code is now rejected) · **CVE-2026-127226** |
| 3 | MAX | OAuth linkage code: the redirect address was not validated (accepted for Alexa, Google, Google Home, IFTTT, Yandex, Apple, SmartThings, HomeKit and Matter), and a forged token minted a code for any account | #1 | Resolved (vendor status) |
| 4 | MAX | A token-exchange function turned a forged token into a genuine server-issued session, valid 60 days | #1 | Resolved (vendor status; previously issued refresh tokens no longer work, which I could not distinguish from natural expiry) |
| 5 | MAX | OAuth linkage-code IDOR: an arbitrary integration and redirect address were accepted, and the real linkage code came back in the response body | #1 | Resolved (vendor status) |
| 6 | CRIT | Account-deletion emails could be forced on any address, and the victim's own deletion flow was locked out | #1 | Resolved (vendor status) |
| 7 | CRIT | Push-notification hijack: an account's push registration could be overwritten, redirecting its notifications | #1 | Resolved (vendor status) |
| 8 | CRIT | Forced unbind of a victim's Alexa / Google Home linkage | #1 | Resolved (vendor status) |
| 9 | HIGH | Forced logout of any account | #1 | Resolved (vendor status) |
| 10 | CRIT | Refresh-token replay: a captured sign-in refresh could be re-sent indefinitely — refresh tokens were not single-use, and every replay minted a fresh access token for the whole 30-day window (3 consecutive replays proven, none revoked) | — | Resolved (vendor status) |

## Device control

| # | Sev | Finding | Root | Status |
|---|-----|---------|------|--------|
| 11 | MAX | Device hijacking by forced share: a victim's devices re-shared to an attacker's account without the owner's consent — proven live on 2 devices (impact reversed) | #1 | Resolved (vendor status) |
| 12 | MAX | Device-cloud credential IDOR: another account's certificate and private key for the device messaging layer, issued on request | #1 | Resolved (vendor status) |
| 13 | MAX | Local-network control key leaked: the device inventory returned a per-device key usable for LAN control (87 of 293 devices in a 100-account sample), plus MAC addresses, WiFi network names and message topics | #1 | Resolved (vendor status) |
| 14 | MAX | Automation BOLA: another account's automations and tap-to-run scenes could be read, created, changed, deleted and executed, with ready-made command payloads | #1 | Resolved (vendor status) |
| 15 | MAX | Live telemetry of any account, read with that account's issued credentials (14 messages in 5 minutes on my capture) | #1 | Resolved (vendor status) |
| 16 | CRIT | Permanent unbind of a stranger's device from its serial number, which is printed on the device's QR label | #1 | Resolved (vendor status) |
| 17 | CRIT | Scheduled cross-account automation: a server-side automation planted from a share-receiving account acts on the shared device at the programmed minute, can recur weekly and is invisible to the device's owner; the same automation can be fired on demand | #1 | Resolved (vendor status) |
| 18 | HIGH | Device settings writable cross-account | #1 | Resolved (vendor status) |
| 19 | HIGH | Sensor history exportable to an arbitrary email address | #1 | Resolved (vendor status) |
| 20 | HIGH | Share-channel credential exposed for every device in the inventory, to the owner as well; with the share relay it reproduced the app's control channel — on/off, color, brightness, state — verified by live state reads | #1 | Resolved (vendor status) |
| 21 | HIGH | Device lock status readable for another account's device | #1 | Resolved (vendor status) |

## Personal data & location

| # | Sev | Finding | Root | Status |
|---|-----|---------|------|--------|
| 22 | CRIT | Home GPS disclosure: sunrise/sunset and geofence automation triggers store the home's coordinates (about 1 m), city and timezone, and the weather-city setting returns the same structure — stored home coordinates recovered for 399,025 accounts (scan completed 2026-10-06) | #1 | Resolved (vendor status) |
| 23 | MAX | Account directory IDOR: a data-export function meant to email a sensor's owner their own export returned the owner's email address in the response body — to whoever asked. With a forged token and sequential device enumeration, a rate-limited scan, run to measure the scale and not to use the data, enumerated 14,785,821 unique account IDs and 14,717,230 unique email addresses (final state 2026-10-03); the device inventory of those accounts counts 37,614,802 devices, 34,085,168 of them listed with one of 629 product references | #1 | Resolved (vendor status) |
| 24 | HIGH | Room-layout disclosure (floor plan of the victim's home) | #1 | Resolved (vendor status) |
| 25 | HIGH | Email alerts on a victim's sensors readable, and subscribable by the attacker | #1 | Resolved (vendor status) |
| 26 | HIGH | AI assistant session/history IDOR | #1 | Resolved (vendor status) |
| 27 | MED | Account enumeration (existing and non-existing email addresses answered differently) | — | Resolved (vendor status) |
| 28 | MED | The AI assistant generated complete command frames for another account's unshared devices ("turn the lights red" → frames delivered) | #1 | Resolved (vendor status) |
| 29 | MED | Repair-order flow: a marketplace order number alone returned the customer's full delivery address — recipient name, street, city, state, ZIP | — | Resolved (vendor status) |

## Android app

| # | Sev | Finding | Root | Status |
|---|-----|---------|------|--------|
| 30 | HIGH | An exported Android component (the geofence receiver) let any local app forge automation triggers | — | Resolved (vendor status) |
| 31 | MED | Permissive WebView (file access, mixed content, unfiltered initial URL) | — | Resolved (vendor status) |

## Infrastructure

| # | Sev | Finding | Root | Status |
|---|-----|---------|------|--------|
| 32 | HIGH | Developer API key generation for any account | #1 | Resolved (vendor status) |
| 33 | HIGH | Cloud speech-service token mintable for any account (cost abuse on the vendor's tenant) | #1 | Resolved (vendor status) |
| 34 | MED | Internal dashboards reachable without IP restriction | — | Resolved (vendor status) |
| 35 | MED | Cross-account persistent write through the Matter QR-code upload | #1 | Resolved (vendor status) |
| 36 | LOW | Web backoffice of an AI product: chat submission was unauthenticated at first audit (fixed between audits); user-content endpoints still answered without authentication, returning database errors with no data exposed | — | Resolved (vendor status) |
| 37 | INFO | Same backoffice: the authentication secret was unset in production and preview, breaking login for everyone rather than weakening it for anyone | — | Resolved (vendor status) |

## Safety

| # | Sev | Finding | Status |
|---|-----|---------|--------|
| 38 | HIGH/CRIT | Kettle (Smart Kettle Pro H717A): the cloud command path turns the heater on with no water-level precondition, and the post-trip latch re-arms after a 3–5 min cooldown, so a remotely driven dry-heating cycle is repeatable. In a controlled, supervised test (outdoors, empty, automatic 90 s kill-switch), the device stayed on past the 90 s bound in 8 of 18 cycles and was stopped only by the researcher's external kill command; the WiFi module stopped answering twice in or right after those phases (cause not established). Limits: the cloud path reports on/off state only, not element temperature, so the logs cannot separate a missed trip from a Keep Warm hold — the vendor's working explanation (Keep Warm + bimetallic thermostat). The vendor's own testing (10+ rounds, including a 7 h 44 min continuous run at 40 °C ambient) did not reproduce the pattern; the original unit is being returned for hardware examination | Listed resolved by the vendor (cloud-side measures deployed 2026-11-19); not re-tested by me |

## CVEs

Assigned by VulnCheck (CNA).

| CVE | Finding |
|----|----------|
| CVE-2026-127225 | 1 — Hard-coded signing secret in the Govee Home Android app, allowing token forgery for any account |
| CVE-2026-127226 | 2 — Missing rate limiting on password-reset code verification |
