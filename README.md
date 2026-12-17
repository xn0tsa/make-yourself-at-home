![Turn off the lights. — Which house? — Surprise me.](which-house.png)

# Make Yourself At Home
## One hard-coded secret inside the Govee Home app signed every user's session. 37 findings, 14.8M accounts, 37.6M devices — and one empty kettle.

**Report Date:** October 2026, updated December 17, 2026 — public disclosure December 17, 2026  
**CVEs:** CVE-2026-127225 (finding 1) · CVE-2026-127226 (finding 2) — assigned by VulnCheck (CNA)

**Researcher:** Sammy Azdoufal ([xn0tsa](https://github.com/xn0tsa))

**Research Type:** Independent. The initial pointer came from **Mei Danowski ([Natto Thoughts](https://nattothoughts.com))**: a contact of theirs had bought a Govee light bulb and found the control app's data collection suspicious. No client, no engagement letter — I registered my own accounts, bought nothing I didn't need, and kept every measurement rate-limited and minimal. Identifiers of third-party accounts encountered during testing are redacted in this writeup.

**Evidence Sources:** Static analysis of the Govee Home Android app, version 7.6.21 (51,611 classes after unpacking a protected multi-dex). API testing against the production backend and the device messaging layer. Device-side verification on real hardware, by reading each device's own state back. Remote control of a Govee Smart Water Timer owned by a second consenting journalist (Sean Hollister). Kettle safety testing (October 12, 2026): 18 remote dry-boil cycles against a collaborating journalist's own Smart Kettle Pro (H717A) — outdoors, camera-supervised, automatic 90-second kill-switch, full per-cycle telemetry delivered to the vendor.

**How to read this:** every finding described here is one Govee has confirmed as resolved in its remediation tracker — two fixes re-tested by me, the rest taken on Govee's written status. This writeup deliberately carries no proof-of-concept code, no interface paths or parameters, no keys and no personal data. The consolidated table is in [FINDINGS.md](FINDINGS.md), and the same story without the jargon is in [EXPLAINED.md](EXPLAINED.md).

---

## The Numbers

| | |
|---|---|
| Accounts in the directory | **14,785,821** |
| Email addresses | **14,717,230** |
| Devices behind one control plane | **37,614,802** |
| Different products among them | **629** |
| …of which kettles | **82,550** |
| …of which heaters | **282,680** |
| Accounts with a machine that heats, boils, humidifies, purifies, ventilates or freezes | **865,566** |
| Accounts whose home coordinates were stored | **399,025** |
| Secrets standing between a stranger and every account | **1** (it shipped inside the app) |
| Wrong password-reset codes accepted on my own account | **9,801** |
| Empty-kettle cycles stopped by my kill-switch instead of the kettle | **8 of 18** |
| Time on the clock when a lamp switched itself off with nobody connected | **02:54** |
| Findings | **37, plus 1 safety issue** |
| Bounty, paid | **$26,900** |

Directory and device counts are frozen at 2026-10-03; the coordinate count is from the scan completed on 2026-10-06; the per-product counts were recounted on 2026-12-17. Details in the chapters and in the footnote.

## Six Sentences, None of Them Comforting

1. Every Govee Home access token was signed with a single **hard-coded secret shipped inside the Android app** — one key for every account, on every phone, recoverable in one guess.
2. Account IDs were small sequential integers, so a forged token spoke for any user — and a token naming an account that did not exist was accepted too, with an empty account created on the spot.
3. The password-reset code was four digits, and the reset path had no attempt lockout: **9,801 wrong codes in my controlled test, zero throttling** — a second way into any account whose email address you know, no token needed.
4. An email-to-account directory scan enumerated **14,785,821 unique accountIds and 14,717,230 real email addresses (frozen 2026-10-03)** through a single IDOR on a data-export function.
5. Server-side, **resources were addressed by trust**: the backend took the account ID from the token and never compared it with the owner of the resource — device inventories (down to a **local-network control key** on 87 of 293 devices in a 100-account sample), automations, room layouts, sensor histories, and the **home coordinates of 399,025 accounts**.
6. The attack surface is not "smart lights." Those accounts own **37,614,802 devices across 629 different products** — 7.97 million smart bulbs and 7.46 million LED strips, but also **1.55 million smart plugs, 282,680 heaters, 82,550 kettles, 243,753 air purifiers, 117,923 fans, 64,560 ice makers and 4,844 smart water timers**. The control plane is uniform, so finding 11 doesn't switch off a stranger's LED strip: it can **bring a kettle to boil in an empty house, run a space heater unattended, and write arbitrary text across a victim's living-room wall**. 865,566 accounts own at least one machine that heats, boils, humidifies, purifies, ventilates or freezes.

---

## Table of Contents

1. [How This Started](#how-this-started)
2. [Executive Summary](#executive-summary)
3. [Background: What is Govee?](#background-what-is-govee)
4. [Finding 1 — The Skeleton Key](#finding-1--the-skeleton-key)
5. [Finding 2 — No Lock On The Front Door](#finding-2--no-lock-on-the-front-door)
6. [Finding 3 — The OAuth Turnstile That Wasn't](#finding-3--the-oauth-turnstile-that-wasnt)
7. [Finding 4 — Persistence: Real Tokens for Fake Sessions](#finding-4--persistence-real-tokens-for-fake-sessions)
8. [Findings 11–21 — Your Devices, My Living Room](#findings-1121--your-devices-my-living-room)
9. [The Wall That Answered](#the-wall-that-answered)
10. [The Tap](#the-tap)
11. [Finding 22 — Where You Live](#finding-22--where-you-live)
12. [Finding 23 — A Directory of 14.8 Million People](#finding-23--a-directory-of-148-million-people)
13. [Finding 17 — 02:54](#finding-17--0254)
14. [Finding 38 — The Kettle That Wouldn't Stay Off](#finding-38--the-kettle-that-wouldnt-stay-off)
15. [Everything Else](#everything-else)
16. [What Govee Got Right](#what-govee-got-right)
17. [The Pattern, Not The Bugs](#the-pattern-not-the-bugs)
18. [Disclosure Timeline](#disclosure-timeline)
19. [If You Own Govee Devices](#if-you-own-govee-devices)

---

## How This Started

At 17:35 on an otherwise ordinary afternoon, this message landed:

> **Hi Sammy, how's going?** a contact told me that she bought a light bulb and found the control app seems collecting data excessively. Of course, the company is a Chinese company — Shenzhen Intellirocks, the app is Govee Home. I was wondering if you are interested in looking into the app and see if something suspicious.
>
> https://nvd.nist.gov/vuln/detail/cve-2024-56968
>
> in 2024, NIST released a CVE related to Govee Home app.

That's Mei Danowski of Natto Thoughts — they link NVD entries the way other people link recipes. The CVE they attached was [CVE-2024-56968](https://nvd.nist.gov/vuln/detail/cve-2024-56968): Govee Home **iOS 6.5.01**, insecure storage of sensitive information, CVSS 6.5, "attackers may access sensitive user information via a crafted payload." A medium. A curtain-twitcher.

I replied the way one does: *"Hey hey! Yeah I can give a look."*

No client. No engagement letter. One friend, one light bulb, one question. I started where the tip pointed: what the app collects. The answer, it turns out, was "less than it hands out." The data *collection* is real — WiFi names, MAC addresses, room layouts, home coordinates — but the story of this audit is that Govee's backend will give you **anyone's** copy of it if you ask it politely.

Before any of that, though, there was the app itself. Govee ships with a commercial protector: a stub Application class, method bodies virtualized into a native VM, an anti-emulator watchdog that kills the process with a deliberate crash and a wiped backtrace. Frida spawns were broken on the test emulator; the gadget preloads broke ART startup. The way through was to stop wrestling the bodyguard and **walk him out of the building**: patching the app until the real code ran unguarded — pure Java, no native watchdog. Total time from APK to full-boot on emulator: a day. Total time from full-boot to the first maximal finding: about an hour. The packer was the strongest security control on the platform.

## Executive Summary

Govee is a consumer IoT company, the brand behind a lot of Amazon best-seller badges in smart lighting. Two brands share one cloud: **Govee** (the bulbs, strips, backlights, lamps, wall panels, outdoor lights, plugs and sensors) and **GoveeLife** (the machines: kettles, heaters, humidifiers, air purifiers, fans, ice makers, water timers). Counted from the frozen scan state of 2026-10-03: **14,785,821 unique accountIds, 14,717,230 unique emails, 37,614,802 bound devices** — 34,085,168 of them listed with one of **629 product references**: 7,972,741 smart bulbs, 7,455,368 LED strips, 5,726,151 sensors and monitors, 3,942,946 TV backlights and light bars, and the part that does more than glow — **282,680 heaters, 281,833 humidifiers and dehumidifiers, 243,753 air purifiers, 117,923 fans, 82,550 kettles, 64,560 ice makers, 4,844 smart water timers**. Every one of them behind the same control plane, behind the same app, behind the same key. The mobile app `Govee Home` fronts an AWS-hosted backend: an API layer for the app, an AWS IoT MQTT broker for device control, OAuth glue for Alexa/Google/IFTTT, and a developer API with its own broker.

**37 findings. 11 maximal-critical, 7 critical, 11 high, 6 medium, 1 low, 1 informational — plus the kettle safety finding, graded high-to-critical.** They collapse into one story:

- **One hard-coded secret** signs every access token. Because accountIds are small sequential integers, a forged token impersonates any user — and a walk of the ID range (finding 23) enumerated **14.8 million accounts**. Most of the findings in this writeup are downstream of this single key.
- **One unthrottled reset path** (4-digit code, unauthenticated) gives a second, token-independent way into any account whose email address you know.
- **One unvalidated redirect** on the OAuth code flow delivers Alexa/Google/IFTTT linkage codes to attacker-controlled servers — voice-control takeover with zero user interaction.
- Server-side, **resources are addressed by trust**: every device, automation, profile, push token and share endpoint accepts the accountId from the token payload without checking ownership. Device inventory, LAN control keys, home GPS coordinates, sensor history, scene lists — all readable and most writable cross-account.
- **The AWS IoT broker itself is correctly scoped** (strict per-account ACL, wildcards and shadow topics refused) — which is exactly why the credential-issuing API in front of it matters: the broker trusts certificates the API hands out to whoever asks. The bouncer checked every badge. The desk printing the badges never asked for ID.
- **The scheduler executes what it is given**: a forged token on a share-receiving account parks **server-side scheduled automations on another account's hardware**, executed by Govee's own scheduler at the minute.

Measured impact (controlled, evidence on file):
- 14,785,821 accountIds / 14,717,230 emails enumerated (frozen 2026-10-03) (finding 23)
- Stored home coordinates — latitude, longitude, city, timezone — for 399,025 accounts (finding 22)
- 87/293 devices across a 100-account sample exposed a LAN control key
- 2 real devices of a third-party account re-shared to my account, live telemetry intercepted (RGB state changes, firmware versions), one automation deleted, one GPS home location recovered — all with two test accounts and one forged token
- The official app's control channel reproduced on real hardware — a wall of lights inside a consenting journalist's home — on/off, color, brightness, each confirmed by reading the device's own state back
- A Govee Smart Water Timer belonging to a second consenting journalist (Sean Hollister), controlled remotely on the same command path
- A server-side automation planted with a forged token turned a light off at 02:54, on the minute, with no attacker connected
- A Smart Kettle Pro (H717A) switched on remotely while empty, 18 times on command: in **8 of 18 cycles (44%)** it was still on past the 90-second bound and was stopped by my own kill-switch rather than by the kettle, and the WiFi module stopped answering twice in or right after those phases — removing the remote OFF exactly when it was needed. What that does and does not establish is in the kettle chapter.

**Remediation status (as of 2026-12-14):** Govee's remediation tracker lists every finding in this writeup as resolved. I verified two of the fixes myself: the token forgery, fixed on November 5 and checked from my side on November 15 (forged tokens are now rejected), and the password-reset lockout, checked on December 1. Preventive measures were deployed on the kettle command path on November 19. A **$26,900 bounty** was assessed and accepted, the payment agreement was signed on December 1, and the bounty has been paid. Public disclosure: **December 17, 2026**.

## Background: What is Govee?

**Shenzhen Intellirocks Technology Co., Ltd.** — the legal entity behind the Govee brand. Prior public record before this audit: [CVE-2024-56968](https://nvd.nist.gov/vuln/detail/cve-2024-56968) (2024, iOS insecure storage, CVSS 6.5). Smart lighting, smart plugs, thermo-hygrometers, heaters, ice makers — the Amazon-native smart-home brand. The app (`com.govee.home`) has tens of millions of installs.

Architecture, quickly: the app talks HTTPS to an API layer, with sensitive request bodies wrapped in an encryption envelope. Device control flows through AWS IoT MQTT: each account gets a certificate and key pair from the API, and its own message topics on the broker. OAuth glue connects Alexa, Google and IFTTT accounts. On paper that is a perfectly sensible diagram. The rest of this writeup is about what the diagram assumed.

---

## Finding 1 — The Skeleton Key

Login returns a signed session token. The signature is the server's way of saying *I issued this* — and that only means something if the signing key is a secret the server keeps. This one wasn't. **The key was hard-coded in the app — the same value for every user, short enough and obvious enough that a one-entry dictionary finds it.** No brute force, no memory dump, no leak: read the app, take the key. Less a secret than a decoration.

Three checks, run only against accounts I controlled or was authorized to test:

1. The recovered key reproduces the signature on my own legitimate token. ✓
2. A token minted for my own account with a **fabricated session identifier and an expiry a year out** is accepted, with full data. The server never cross-checks the session against its own store.
3. A token naming an **account ID that does not exist** is accepted too — and the backend provisions a fresh account shell on the spot. Any integer authenticates. The server didn't just hold the door for a stranger; it tidied a room and made the bed. Make yourself at home.

Sequential accountIds make this a fleet-wide skeleton key: there is nothing to enumerate and nothing to guess about the format, only an integer to increment.

**What the fix needed:** a per-environment random secret of real length *and revocation of every issued token (access and refresh)*, since fixing the signature alone leaves finding 4's sessions alive — and a check that a token's accountId corresponds to a real session.

## Finding 2 — No Lock On The Front Door

Password reset asks for one thing: a **4-digit code** (10,000 combinations) emailed to the account holder.

The *sibling* check used by the signup flow locks after 2 wrong attempts. The reset path **did not**. I verified with a controlled, self-targeted brute force on my own account: **9,801 wrong codes across re-issuance cycles, zero lockout** — the only rate limit in the path was a daily cap on *sending* the code email. The server put a limit on how many letters it would post, not on how many guesses it would entertain.

Combined with any known email address, this is account takeover of arbitrary accounts: 10,000 requests at a polite rate is under two hours from one connection. Four digits, ten thousand combinations, and the patience of a houseplant.

## Finding 3 — The OAuth Turnstile That Wasn't

Linking a voice assistant to a Govee account mints a one-time linkage code. The flow that issues it had two independent flaws:

- **No session validation:** a forged token (finding 1) yielded a code for any account. Three codes minted during testing, for accounts I controlled or was authorized to test.
- **No redirect validation:** an arbitrary address on a domain I control was accepted verbatim for every integration — Alexa, Google, Google Home, IFTTT, Yandex, Apple, SmartThings, HomeKit, Matter. The code is delivered straight to the attacker's server. No phishing, no interception, no user interaction.

Chain: finding 1 + finding 3 = "OK Alexa, turn off the stranger's lights," permanently, in one request. The turnstile exists so the ticket lands in the right hands. It span for anyone.

## Finding 4 — Persistence: Real Tokens for Fake Sessions

One token-exchange function did something worse than accept a forged token. Handed one, it returned — not a refresh of the forged token — a **genuine server-issued session**: a fresh session identifier, expiry +60 days, for whatever account the forged token claimed. Verified on two test accounts. That is the difference between a forged badge and the front desk printing you a real one.

This is the finding that survives the patch of finding 1. Even after Govee rotates the signing secret, sessions minted this way keep working: they were issued by Govee. Any incident response must assume attacker sessions persist up to 60 days post-rotation unless sessions are force-expired server-side.

## Findings 11–21 — Your Devices, My Living Room

Everything a legitimate account can do to *its own* devices, a forged-token request could do to anyone's — the resource endpoints trusted the token's accountId without ownership checks. The backend had one rule about who you were, and the rule was "you tell me":

| What the API hands out | What it gives the attacker |
|---|---|
| The device inventory | Full inventory: device names ("Porch String Light"), WiFi/BLE MACs, room assignment, online state, WiFi network names — and a **local-network control key** (87/293 devices in a 100-account sample) |
| Device sharing | Re-share the victim's devices to the attacker's account — proven live (2 devices of a third-party account; impact reversed and identifiers redacted) |
| Device-cloud credentials | The victim's **certificate + private key** for the device messaging layer. The broker's strict ACL then scopes the attacker to *exactly* the victim's topics |
| The account's message feed | Live telemetry: state changes, RGB values, firmware versions — 14 messages in 5 minutes on my capture |
| The victim's automations and scenes | Read, create, **delete** (proven), toggle and fire them; ready-made command payloads included |
| Device lock state | Read whether a stranger's device is locked |
| Device removal | Permanently unbind a stranger's device — the serial is printed on its QR label |

### One Cloud, 629 Products

Govee sells itself as a lighting brand. The inventory disagrees. The most common product on the platform is not a strip light — it is a **smart bulb** (3,625,553 of a single reference), and the catalogue runs from there to ice machines and a rice cooker. Counted on 2026-12-17, the 34,085,168 devices that carry a product reference break down across **629 products** like this:

| What's on the account | Devices | Notes |
|---|---|---|
| Smart bulbs | **7,972,741** | 53 products |
| LED strip lights | **7,455,368** | 120 products |
| Sensors and monitors | **5,726,151** | thermometers, hygrometers, outdoor and motion sensors — 67 products |
| TV backlights and light bars | **3,942,946** | 49 products |
| Lamps | **2,393,071** | floor lamps, table lamps, uplighters |
| String, curtain, rope and outdoor lights | **2,064,782** | 112 products, permanent outdoor lighting included |
| Smart plugs | **1,550,115** | whatever is plugged into them inherits the same switch |
| Ceiling lights and downlights | **831,775** | 33 products |
| Wall panels and light walls | **467,986** | Glide, Hexa, light walls — the ones you can write on |
| Vehicle lights | **421,960** | underglow kits included |
| Heaters | **282,680** | space heaters, tower heaters |
| Humidifiers and dehumidifiers | **281,833** | 13 products |
| Air purifiers | **243,753** | one of them for pet owners |
| Fans and ceiling fans | **117,923** | 11 products |
| Kettles | **82,550** | five products, the Smart Kettle Pro among them |
| Ice makers | **64,560** | nugget ice makers included |
| Smart water timers | **4,844** | a valve screwed onto an outdoor tap |
| Everything else | **180,130** | star projectors, aroma diffusers, a rice cooker, a smart jump rope |

What that means once a stranger holds the switch:

| Counted in the enumerated fleet | What remote control means |
|---|---|
| 21.8 million bulbs, strips, TV backlights and lamps, plus 2.06 million strings, curtains and outdoor lights | Harassment, presence inference (on/off = someone home), "porch light off" before a break-in |
| **Wall panels and light walls (467,986)** | The app's DIY mode renders **arbitrary custom text, GIFs and scenes** on the victim's wall. An attacker doesn't just flip a switch — **they can write on your living-room wall** |
| **1,550,115 smart plugs** | Everything already plugged in — a lamp, a heater, a router — becomes remote-controlled on the same command path |
| **64,560 ice makers** | Water appliance left running unattended |
| **82,550 kettles** | A **boiling-water heating element** with keep-warm scheduling, remotely ignitable in an empty house — the classic "smart kettle fire" class |
| **282,680 heaters** | An unattended **heating element** on the same control plane |
| **281,833 humidifiers and dehumidifiers** | Water + mist appliance, same control plane |
| **4,844 smart water timers** | A valve on an outdoor tap, open to whoever holds the switch — water where nobody is watching |
| **5,726,151 sensors and monitors** | The telemetry class: continuous home-climate history, readable — a running log of when somebody is home |

The kettles and heaters are the reason this is a safety issue and not a prank portfolio: every one of them answers the same power command, and the command formats were served ready-made with the victim's own automations.

One more thing the inventory hands out (finding 20): for every device, a **share-channel credential** — including to the device's owner, for whom it has no legitimate meaning. With the relay that shared accounts use, it is a complete control path. Turn off, turn on, set color, set brightness — on a real light, over the internet, verified by the only referee that counts, the device's own state read.

The contrast worth noting: **the AWS IoT broker itself was the only component that consistently said no.** Wildcards, cross-account subscribes, shadow topics — all refused, connection dropped. The broker was configured by someone who understood MQTT ACLs. The API handing out the credentials in front of it just gave them to whoever asked.

## The Wall That Answered

A table of what the API hands out is one thing. A wall of lights in somebody's house doing what a stranger's laptop says is another, and on the night of October 10 I got to watch the second one.

The house belonged to the collaborating journalist, who had agreed to the test and was following it on her own camera while we messaged. The lights on the wall were mine, registered to my account and shared with hers — which is exactly the arrangement the share model is built for, and exactly the arrangement finding 17 walks through. On my side: a laptop, and the same requests the official app sends. No app, no phone, no proximity, nothing installed on the lights.

Off. On. A color — the wall went **blue**. Brightness down, brightness up. Each time, the light reported its own state back: not a server replying "OK", the device itself stating the color it was showing. The permanent outdoor lights still showed **red** from a command sent earlier. And between commands the account's message feed kept up a quiet commentary: 14 status messages in five minutes, the house describing its own evening to whoever was listening.

If "presence inference" in the table above felt abstract, it looked like this: a status line every twenty seconds or so, telling whoever cared to listen what the devices in a real home were doing.

The wall takes text as well. I gave it three words: **I SEE YOU**.

Nothing about that evening required the wall's owner to do anything, or notice anything.

## The Tap

The wall was the show. The tap was the part that made me sit back.

A second journalist, **Sean Hollister** — a colleague of the first — had agreed to the same kind of test. His device was a **Govee Smart Water Timer** — the small gadget that screws onto an outdoor faucet and opens the water on a schedule. Same laptop, same requests the official app sends, nothing installed on the device. I sent the command. The tap took it.

A light that obeys a stranger is a nuisance. A tap that obeys a stranger is water where nobody is watching: a hose running in a garden, a valve opened at noon on a working day, for exactly as long as nobody notices. The catalog lists **4,844 of them**.

And for the attacker there was still one inconvenience left: I had to sit at the laptop to keep control. The 02:54 chapter is about removing that too.

## Finding 22 — Where You Live

The "sunset automation" feature (turn lights on at dusk) stores the user's home coordinates in the automation trigger so the server can compute local sunset — **GPS to about a metre, plus the city name and timezone**. (Recovered during verification on an account whose owner had agreed to the test; not shown here.)

Read with a forged token, it worked for any account: the coordinate scan, completed on October 6, returned **stored home coordinates for 399,025 accounts** (398,026 distinct positions) — latitude/longitude, city, timezone. Two sibling channels exist on top: the per-device weather-city setting, which returns the same structure when configured, and geofence automations, which carry the fence's coordinates — both confirmed in the app's data model.

To switch a lamp on at dusk, a server needs to know when dusk is. It does not need to know which house the lamp is in, to the metre.

For a fix, the coordinates never need to leave the server at all: a timezone offset is sufficient to compute dusk.

## Finding 23 — A Directory of 14.8 Million People

An API function meant to email a sensor's owner their own data export **returned the owner's email address in the response body** — to whoever asked. Combined with sequential device enumeration, a rate-limited scan — run to measure the thing, not to use it — enumerated **14,785,821 unique accountIds and 14,717,230 unique emails** (frozen 2026-10-03). Govee's own staff are in there, on the company's mail domain (`@ihoment.com`), including some of the very first accounts ever created. Government and military mail addresses resolve too: **1,641 `.gov`/`.mil` accounts** — school districts (`schools.nyc.gov`, `education.nsw.gov.au`), state agencies (`ky.gov`, `maryland.gov`, `utah.gov`), the Department of Veterans Affairs (`va.gov`), and **13 `army.mil`** — with a device inventory attached to each.

That directory is the ammunition store for findings 1, 2 and 3 (forge by ID, reset by email, link by account). It converts "any account" from theory to a mailing list.

Counting the device inventory of the enumerated directory (14,785,821 unique accounts): **37,614,802 bound devices** — the catalogue above, 629 products from bulb to rice cooker.

---

## Finding 17 — 02:54

A channel you have to hold open is a session. Something better was on the shelf: getting the server to hold it for you.

The share model provided the angle. A shared light is controllable by the account it is shared with — and a forged token (finding 1, still working at the time) speaks for any account, including one that merely receives shares. So: forge a token for a share-receiving account and write a server-side timer automation against the light of the account that shared it. The template came free — reading an existing automation hands out a working automation's exact command format, device included. The real "lights on at dusk" template that served as the model carries the owner's home coordinates in its trigger: the "Where You Live" chapter again, delivered as a bonus with the weapon.

The rule was set for 02:54. At 02:54, on the minute, the Govee server turned the light off. The state read confirms it; nobody was connected; the schedule did the work — and the scheduler was, to be fair, only doing its job. The rule can repeat on any selection of weekdays, it survives the attacker vanishing entirely, and the owner never sees it — the automation lives in the forged receiver's account, not in theirs.

Neither account in the test belonged to a stranger. The light was mine; the forged token claimed the account of a collaborating journalist who had agreed to the test and whose account held a share on that light. Against a stranger's hardware, the implant needs no interaction from anyone. It is not malware on the device — nothing to persist, nothing to detect on the lamp. It is an instruction parked in the cloud's own scheduler, executed by the cloud's own infrastructure, against hardware its author has never touched.

A sibling function later showed the same automation can be fired on demand instead of on schedule — the server replays the stored command on request, across accounts.

---

## Finding 38 — The Kettle That Wouldn't Stay Off

This is the part of the writeup where I stop being clever and start being careful.

Earlier in this writeup there is a sentence about what remote control *means* — "a boiling-water heating element with keep-warm scheduling, remotely ignitable in an empty house" — and that was the one I wasn't willing to leave as a sentence. The counted fleet carries **82,550 kettles**, and the Smart Kettle Pro (H717A) is, in my assessment, the most dangerous appliance Govee sells: the cloud layer will switch it on from anywhere on Earth without asking the one question that matters — whether there is water in it.

So on October 12 I replaced the claim with a measurement. The setup, stated in full, because it carries both the ethics and the error bars: outdoors, on a non-flammable surface; the kettle empty and never filled; **a collaborating journalist's own device, with explicit consent**, supervised through a live camera feed that both of us watched for the entire session; and a software kill-switch on my side that force-turned the kettle off the moment any dry-heating phase passed **90 seconds** without the device stopping itself. No heating phase below ran uncontrolled while the radio link was alive. The safety margin in this test was mine, not the kettle's — that distinction is the finding.

**The first dry start was almost reassuring.** A remote power-on — over the same cloud command path the official app uses — reached an empty kettle, and it began to heat: switched on, no precondition, no refusal, setpoint 100 °C. The device-side dry-boil protection tripped after **~38 seconds** and cut the element. An immediate second power-on was ignored; a protection latch was active. Credit where due. Then the latch gave itself away: **after three to five minutes of cooldown it re-arms on its own**, and the remote restart goes through again. A latch that re-arms on a timer is not a latch, it is a delay — and for an attacker holding the command primitives above, the retry is free.

**Eighteen dry-heat cycles later, the kettle had stayed on past the 90-second bound in 8 of them (44%) — and each of those phases was ended by my kill-switch, not by the kettle.** The misses had a rhythm, and the rhythm is the part that stayed with me: in the first session of twelve cycles it was **every third cycle**; after a rest, the second session missed **two cycles in every three**. And twice, both times in or right after an unprotected phase, **the WiFi module stopped answering** — once it came back after ~20 minutes, once it stayed silent for the rest of the session — taking the remote OFF with it. The only emergency stop that exists for a distant owner is the same radio. What caused those two dropouts is not established — heat, a connectivity fault and API rate limiting are all still on the table, and it is part of what the hardware examination is for. No fire occurred. That sentence belongs to the kill-switch and the empty outdoor bench: in ten of the eighteen cycles the kettle stopped itself, and in the other eight it did not.

**Govee's answer to this data was concrete: preventive measures deployed on November 19.** The cloud now limits repeated remote power-on commands, and the dry-boil lockout was extended **from 30 seconds to 1 hour** — the latch finally outlasts an attack cycle instead of an attention span. Govee's remediation tracker lists this finding as resolved; the cloud-side measures above are what has been deployed to my knowledge, and I have not re-run the test.

Their engineering has not reproduced the misses: more than ten rounds of testing, including a 7-hour-44-minute continuous run at 40 °C ambient. Their working explanation is an interaction between the Keep Warm function and a mechanical bimetallic thermostat — above the Keep Warm temperature, they say, the kettle can stay powered on with its display lit while the element is not actively heating. That may account for some of what I logged, and I can't rule it out from my own data: the cloud path reports on/off state only, never element temperature, so my telemetry cannot tell a missed trip from a Keep Warm hold. What it does show is that an empty kettle stayed on past 90 seconds in 8 of 18 cycles, on a rhythm, and that the radio dropped out twice around those phases. The open difference between the two test methods is the one I'd examine first: theirs ran continuous, mine cycled — heat, trip, cool, re-arm, restart, on schedule, from a distance. We agreed the original unit goes back to their engineers for a direct examination rather than repeating the hazardous runs. Until that is settled, read the 44% as what my logs recorded, not as a settled verdict on the hardware.

The most dangerous appliance in the catalog turns out to be the one whose safety system assumes whoever holds the switch is standing next to it.

---

## Everything Else

Full consolidated table in [FINDINGS.md](FINDINGS.md). Highlights not covered above:

- **The account itself (6–10):** account-deletion emails could be forced on any address and the victim's own deletion flow locked; push notifications could be redirected by overwriting the account's registration; Alexa and Google Home linkages could be unbound; any account could be logged out; and a captured sign-in refresh could be replayed at will, minting fresh access tokens for a month.
- **More of the home (18–19, 24–29):** device settings writable, sensor history exportable to an arbitrary address, the floor plan of a victim's home readable, email alerts on someone's sensors readable and subscribable, the AI assistant's session history readable — and its command generator willing to produce command frames for another account's devices. Existing and non-existing email addresses answered differently, and a marketplace order number alone returned a customer's full delivery address.
- **The Android app (30–31):** an exported component let any local app forge geofence triggers and fire the victim's automations; the in-app WebView ran permissive.
- **Infrastructure (32–37):** an API key for the developer platform could be generated for any account; a speech-service token could be minted on Govee's cloud tenant (someone else's cloud bill); internal dashboards were reachable without IP restriction; a QR-code upload allowed a cross-account write; and a web backoffice for an AI product had an unauthenticated chat endpoint (fixed between audits) and a missing authentication secret.

## What Govee Got Right

Credit where due — this section matters because it shows the failure is architectural, not universal:

- **The PSIRT, once moving**: the first reply took a nudge — nine days and one follow-up after my first email — but everything after it was pace: the root cause fixed **3 days** after the full report arrived, **10 Critical/Max findings confirmed resolved within 9 days and 16 within 14**, preventive kettle measures deployed on **November 19**, and a **$26,900 bounty** assessed, accepted and paid. Disclosure done roughly the way it is supposed to work.
- **AWS IoT ACLs**: strictly scoped per-account; every wildcard and shadow subscribe refused; clientIds bound. The cleanest broker config I've tested, including banks. The account-owner policy is read-only at heart — publish refused on both the account and device topics, identically over every port and protocol I tried.
- **OTP scoping and lockout** on the *signup* verification path (2 attempts, typed codes) — the reset path (finding 2) just never got the same treatment. It has now: the reset path locks the same way (verified December 1 — the third wrong code is rejected).
- **Refresh-token device binding** (an unknown client identifier is rejected).
- **Environment token scoping**: prod tokens are rejected on non-prod hosts and vice versa; no environment confusion worked.
- **The partner broker** for the developer API: authenticated per API key, ACL limited to the key's exact topic — even sub-wildcards of one's own topic are refused.

The same point from the other side: the crypto was fine, the broker was fine, the packer was genuinely good. The breaches live where nobody thought a wall was needed.

## The Pattern, Not The Bugs

Three roots, a long tail of symptoms. If Govee patches every finding individually, they will be re-hacked: every IDOR in this report is the same missing line — *the accountId in the token was never compared to the owner of the resource*. The lever-pulls:

1. **Rotate the signing secret, expire every session** (kills finding 1's tree and strands finding 4).
2. **Verify ownership at the resource layer** — one middleware, ~20 endpoint families.
3. **Treat unauthenticated account-recovery as the crown-jewel surface it is**: lockout, longer codes, rate limits.
4. **A share is a limited grant, not a credential**: the scheduler should not execute, on one account's hardware, whatever an account that merely received a share deposits there.

And the industry-level pattern, same as the last one: the **authorization model was never designed** — it accreted, endpoint by endpoint, each one trusting the client to say who it was. The kettle is the same lesson cast in metal: the safety-critical interlock was engineered for an owner who forgets the water once — not for an attacker who can cycle the heating element remotely, on schedule, indefinitely, while the cloud forwards every command without asking a single question.

## Disclosure Timeline

- **2026-09-30** — Research begins (independent; own test accounts).
- **2026-10-01 → 10-03** — Account-plane testing; findings consolidated; directory counts frozen; this writeup prepared.
- **2026-10-03** — First private notification to Govee's security address; automated acknowledgement.
- **2026-10-06** — Coordinate scan complete: stored home coordinates recovered for 399,025 accounts.
- **2026-10-10 → 10-11** — Device-control testing: the official app's control channel reproduced end-to-end on real hardware, and the scheduled automation executed at 02:54.
- **2026-10-12** — Kettle test: 18 remote dry-boil cycles on an H717A Smart Kettle Pro (outdoors, camera-supervised, 90-second kill-switch). Follow-up sent to Govee.
- **2026-10-13** — First human reply from the PSIRT: send the report; a reward may be offered.
- **2026-11-02** — Full report sent to the PSIRT.
- **2026-11-05** — Root-cause fix deployed — 3 days after receipt of the full report.
- **2026-11-08** — Evidence repository shared with the PSIRT.
- **2026-11-11** — 10 Critical/Max findings confirmed resolved.
- **2026-11-15** — Kettle test logs delivered as agreed; token fix independently verified from my side.
- **2026-11-16** — 16 Critical/Max findings resolved; bounty assessed at $26,900 — accepted.
- **2026-11-19** — Preventive kettle measures deployed: cloud-side limiting of repeated power-on commands, dry-boil lockout extended from 30 seconds to 1 hour.
- **2026-11-22** — Govee's own kettle testing (10+ rounds, including a 7 h 44 min continuous run at 40 °C ambient) does not reproduce the pattern; I send my test script.
- **2026-12-01** — Bug bounty payment agreement signed. Password-reset lockout verified from my side: two wrong codes are accepted for verification, the third is rejected as "too many attempts". CVE IDs assigned by VulnCheck for findings 1 and 2.
- **2026-12-14** — Govee's remediation tracker lists every finding in this writeup as resolved, the account directory included; bounty paid.
- **2026-12-17** — Public disclosure.

## If You Own Govee Devices

The token forgery was fixed on November 5 and independently verified on November 15, which closes the forging chain at the root, and the password-reset lockout was verified the same way on December 1. Govee lists every other finding here as resolved. What a fix cannot undo is whatever was left behind before it, so it is worth a ten-minute check:

- **Shares:** open each device's sharing settings and remove any account you don't recognize. A share is control of the device.
- **Automations and scenes:** delete any you didn't create.
- **Voice assistants:** unlink Alexa, Google and IFTTT integrations you don't actively use; unlinking shrinks the blast radius.
- **Your email:** use a unique address for the Govee account — the directory made re-used addresses valuable targets.
- **A Govee Smart Water Timer:** check its schedules and who it is shared with. A valve that opens on command is worth the ten seconds.
- **If you own a GoveeLife kettle** — the Smart Kettle Pro (H717A) in particular: do not leave it empty, plugged in and connected while unattended. The November 19 measures throttle repeated remote power-on commands and hold the dry-boil lockout for an hour, but the device-side interlock is still the last line of defense, and in my test an empty kettle stayed on past my 90-second bound eight times in eighteen. Unplug it when you leave the house. A kettle gains nothing from being reachable.

---

*All directory-derived counts in this document are from the frozen scan state of **2026-10-03** (14,793,979 rows → 14,785,821 unique accounts / 14,717,230 unique emails / 37,614,802 devices); the home-coordinate count is from the scan completed on **2026-10-06** (463,099 stored locations → 399,025 accounts); the per-product counts were recounted on **2026-12-17** over the 34,085,168 devices that carry a product reference. Third-party identifiers in this document are redacted. Impact numbers are floor values from rate-limited, deliberately minimal measurement. No proof-of-concept code is published with this writeup.*
