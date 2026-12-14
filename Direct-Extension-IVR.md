# Direct Extension Dialing IVR (`vm_V7J7Vk.tcl`)

A production-ready TCL IVR (Auto-Attendant) script for Cisco IOS / IOS-XE voice gateways. It greets inbound callers, checks business hours and public holidays, collects extension digits with real-time regex pattern validation, and manages multi-tier failover to a local operator or backup call center.

---

## Core Capabilities

* **Business Hours & Holiday Schedule:** Calculates local time (UTC+3 / Moscow time) to verify working hours (08:00–18:00), weekends, and hardcoded public holidays.
* **Digit-by-Digit Pattern Validation:** Evaluates each entered DTMF digit against Cisco-style number masks (e.g., `2...`, `3[0-5]..`) in real time. Invalid digits trigger an immediate error prompt without waiting for full extension length.
* **Music on Hold (MoH) During Input:** Plays background hold music (`-background`) while prompting the caller to re-enter an extension.
* **Caller ID (ANI) Display Name Spoofing:** Matches specific incoming mobile numbers (`leg_ani`) and overrides `displayInfo` (e.g., `Director(mobile)`, `Buhgalter(mobile)`) before bridging the call.
* **Multi-Tier Failover:** Retries failed extension calls up to `maxTry` (default: `2`), falls back to a local operator upon timeout or repeated failure, and optionally routes to a global backup call center (`globalCC`) if the local operator is unavailable.

---

## Architecture & Procedure Breakdown

| Procedure | Responsibility |
| :--- | :--- |
| `init` | Cisco IOS service initialization hook (intentionally empty). |
| `setCallVars` | Reads `param` values from Cisco IOS CLI, initializes call counters (`currentTry = 0`, `maxTry = 2`, `waitingTime = 20`), loads numbered `pattern(1..N)` masks (with fallback to comma-separated `pattern`), and maps audio prompt paths on `bootflash:`. |
| `getDate` | Adds `+10800` seconds (UTC+3) to system epoch time (`clock seconds`) and sets `workingTime` to `0` on Saturdays, Sundays, outside `08:00–17:59`, or on listed public holidays. |
| `PlayWelcome` | Answers the incoming call leg (`setupack`, `proceeding`, `connect`). During working hours, starts DTMF collection and plays the welcome prompt. Outside working hours, transitions to `CALLDISCONNECTED`, plays `welcome` + `noWorkingTime` + `goodbye`, and drops the call. |
| `playTakeNumber` | Resets `userBuffer` and checks `currentTry <= maxTry`. Plays `takeNumber.au` with background MoH (`music-on-hold.au`) and starts timer `t1` (`20s`). Routes to `GoToOperator` if retry limit is exceeded. |
| `ValidateCliPatterns` | Converts Cisco wildcard patterns (`.` and `[x-y]` ranges) into standard TCL regular expressions matching the exact length of `userBuffer`. Returns `1` on partial match or `0` on mismatch. |
| `CheckDigitByDigit` | Triggered on every DTMF keypress (`ev_digit_end`). Stops media playback on the first digit, validates the buffer via `ValidateCliPatterns`, and initiates outbound call setup once `lenToFix` digits are collected. |
| `CheckCallersAndConnect` | Inspects `leg_ani` to set custom `callInfo(displayInfo)` labels for VIP numbers, then places the outbound call leg (`leg setup`). |
| `CallIsConnect` | Evaluates outbound call setup status (`evt_status`). Transitions to `CALLACTIVE` on `ls_000` (answered); otherwise delegates to `HandleEmployeeCallFailure` or `HandleOperatorCallFailure`. |
| `HandleEmployeeCallFailure` | Increments `currentTry`. Plays `noExist.au` (on `ls_020`) or `noAnswer.au`, returning to `TRYAGAIN` if attempts remain, or routing to `GoToOperator`. |
| `HandleOperatorCallFailure` | If the local operator fails and `go2GCC` is enabled (`1`), plays `toGlobalCC.au` and routes to `globalCC` (`09048455`). Otherwise, plays `mailfunction.au` + `signal.au` and disconnects. |
| `GoToOperator` / `ConnectToLocalOperator` | Stops timers/media, plays `toOperator.au`, and dials `prefix + operdn`. |
| `AbortCall` | Gracefully terminates the call session (`call close`). |

---

## CLI Configuration Parameters (`param`)

Configure these parameters under the `application` -> `service` section in Cisco IOS:

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `name` | String | Yes | Company or branch identifier used in debug console logs (`IVR - [name]`). |
| `operdn` | String | Yes | Local operator/receptionist extension number (without prefix). |
| `prefix` | String | Yes | Dial-peer routing prefix prepended to all internal extensions and `operdn`. |
| `length` | Integer | Yes | Expected internal extension length (e.g., `4`). |
| `go2GCC` | `0`/`1` | Yes | Enables (`1`) or disables (`0`) failover to the backup global call center (`globalCC`) if the local operator is unreachable. |
| `welcome` | Path | Yes | Full path to the company welcome audio file (e.g., `bootflash:/ivr/prompts/welcome.au`). |
| `pattern(1)` ... `pattern(N)` | String | Yes | Numbered Cisco extension masks for digit-by-digit validation (e.g., `2...`, `3[1-5]..`). |
| `pattern` | String | Legacy | Optional comma-separated list of masks used only if `pattern(1)` is not defined. |

### Hardcoded Constants (Inside Script)
* **Timezone Offset:** `UTC+3` (`+10800` seconds)
* **Business Hours:** Monday–Friday, `08:00` – `18:00`
* **Public Holidays (`DD.MM`):** `01.01–08.01`, `23.02`, `08.03`, `01.05`, `09.05`, `12.06`, `04.11`
* **Input Timeout (`waitingTime`):** `20` seconds (`timer t1`)
* **Max Retry Attempts (`maxTry`):** `2`
* **Backup Call Center (`globalCC`):** `09048455`

---

## Required Audio Prompts

> [!IMPORTANT]
> **Strict Codec Requirement (G.711 u-law):** Because Cisco IOS TCL IVR media engine natively plays `.au` prompts in **G.711 u-law (`g711ulaw`)**, **all audio files must be encoded strictly in G.711 u-law, 8 kHz, 8-bit, mono (`.au`)**. Furthermore, **every inbound `dial-peer` invoking these IVR services must explicitly enforce `codec g711ulaw`** (do not use `voice-class codec` with multiple codecs if `g711alaw` or `g729` can be negotiated, as codec mismatch will cause silent prompts or call drops).

Store all prompts in `bootflash:/ivr/prompts/`:

| File Path | Trigger Condition |
| :--- | :--- |
| `bootflash:/ivr/prompts/goodbye.au` | Played before disconnect after non-working hours announcement. |
| `bootflash:/ivr/prompts/noWorkingTime.au` | Played when a call arrives outside business hours or on holidays. |
| `bootflash:/ivr/prompts/takeNumber.au` | Prompts caller to dial an extension number. |
| `bootflash:/ivr/prompts/music-on-hold.au` | Background music played during `takeNumber.au`. |
| `bootflash:/ivr/prompts/busy.au` | Reserved busy prompt (defined in `setCallVars`). |
| `bootflash:/ivr/prompts/noExist.au` | Played when entered digits violate CLI masks or gateway returns `ls_020`. |
| `bootflash:/ivr/prompts/toOperator.au` | Played before transferring the call to the local operator. |
| `bootflash:/ivr/prompts/noAnswer.au` | Played when the dialed extension does not answer or is busy. |
| `bootflash:/ivr/prompts/toGlobalCC.au` | Played before failover transfer to the backup call center. |
| `bootflash:/ivr/prompts/mailfunction.au` | Played on critical failure when both local operator and backup CC fail *(note spelling in script)*. |
| `bootflash:/ivr/prompts/signal.au` | Follow-up tone played after `mailfunction.au` before disconnect. |

---

## Finite State Machine (FSM) Transitions

```text
[CALLCOMES]
   ├── ev_setup_indication ──> PlayWelcome()
   │                             ├── (Non-working hours) ──> [CALLDISCONNECTED]
   │                             └── (Working hours) ──────> Plays welcome.au
   └── ev_media_done ────────> playTakeNumber() ───────────> [TRYING]

[TRYING]
   ├── ev_digit_end ─────────> CheckDigitByDigit()
   │                             ├── (Invalid mask) ─────────> [TRYAGAIN]
   │                             └── (Full valid match) ─────> [CALLCONNECTED]
   ├── ev_named_timer (20s) ─> GoToOperator() ─────────────> [CALLOPERATOR]
   └── ev_collectdigits_done > DoNothing()

[TRYAGAIN]
   └── ev_media_done ────────> playTakeNumber() ───────────> [TRYING]

[CALLOPERATOR]
   └── ev_media_done ────────> ConnectToLocalOperator() ───> [CALLCONNECTED]

[CALLCONNECTED]
   └── ev_setup_done ────────> CallIsConnect()
                                 ├── (ls_000 Answered) ──────> [CALLACTIVE]
                                 ├── (Employee fail <= max) ─> [TRYAGAIN]
                                 ├── (Employee fail > max) ──> [CALLOPERATOR]
                                 ├── (Operator fail + GCC) ──> [CALLCONNECTED]
                                 └── (Critical fail) ────────> [CALLDISCONNECTED]

[CALLACTIVE]
   └── ev_disconnected ──────> AbortCall() ────────────────> [CALLDISCONNECTED]

[CALLDISCONNECTED]
   └── ev_media_done / ev_disconnected / ev_disconnect_done ─> AbortCall()
```

---

## Multi-Tenant Cisco IOS Configuration Example

Because all company-specific settings (welcome prompts, extension lengths, regex patterns, routing prefixes, and operator numbers) are passed via CLI parameters, **a single `.tcl` script file can serve multiple companies or branches simultaneously** without duplicating code.

Below is an example hosting **three independent companies** on the same voice gateway:

```cisco
application
 ! --- Company A: Main Office (4-digit extensions, GCC failover enabled) ---
 service ivr-company-a bootflash:/ivr/vm_V7J7Vk.tcl
  param name CompanyAlpha
  param operdn 1000
  param prefix 881
  param length 4
  param go2GCC 1
  param welcome bootflash:/ivr/prompts/alpha_welcome.au
  param pattern(1) 2...
  param pattern(2) 3[0-5]..
 !
 ! --- Company B: Regional Branch (3-digit extensions, GCC failover disabled) ---
 service ivr-company-b bootflash:/ivr/vm_V7J7Vk.tcl
  param name CompanyBeta
  param operdn 500
  param prefix 882
  param length 3
  param go2GCC 0
  param welcome bootflash:/ivr/prompts/beta_welcome.au
  param pattern(1) 5..
  param pattern(2) 6[1-9].
 !
 ! --- Company C: Holding Subsidiary (5-digit extensions, single range mask) ---
 service ivr-company-c bootflash:/ivr/vm_V7J7Vk.tcl
  param name CompanyGamma
  param operdn 70000
  param prefix 883
  param length 5
  param go2GCC 1
  param welcome bootflash:/ivr/prompts/gamma_welcome.au
  param pattern(1) 7[1-4]...
 !
!
! --- Inbound Dial-Peers (Must enforce codec g711ulaw) ---
dial-peer voice 101 voip
 description Inbound DID for Company Alpha
 service ivr-company-a
 session protocol sipv2
 incoming called-number 74951111111
 codec g711ulaw
 dtmf-relay rtp-nte
 no vad
!
dial-peer voice 102 voip
 description Inbound DID for Company Beta
 service ivr-company-b
 session protocol sipv2
 incoming called-number 74952222222
 codec g711ulaw
 dtmf-relay rtp-nte
 no vad
!
dial-peer voice 103 voip
 description Inbound DID for Company Gamma
 service ivr-company-c
 session protocol sipv2
 incoming called-number 74953333333
 codec g711ulaw
 dtmf-relay rtp-nte
 no vad
!
```
