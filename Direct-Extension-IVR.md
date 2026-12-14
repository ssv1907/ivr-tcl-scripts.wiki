# Direct Extension Dialing IVR (`vm.tcl`)

A production-ready TCL IVR (Auto-Attendant) script for Cisco IOS and IOS-XE voice gateways (ISR, ASR, CSR 1000v / C8000v). It greets inbound callers, validates business hours and public holidays, collects extension digits with real-time regex validation, and manages multi-tier failover to a local operator or backup call center.

---

## Architectural Design: Why It Works This Way

Cisco IOS TCL IVR 2.0 is strictly **event-driven and asynchronous**. Commands like `media play` or `leg setup` do not block script execution—they instruct the gateway's DSP/media engine to start an action and immediately return control to the TCL interpreter.

Because of this architecture:
1. **State Machine Driven (`ivr_fsm`):** The script tracks call progress through explicit states (`CALLCOMES`, `TRYING`, `TRYAGAIN`, `CALLOPERATOR`, `CALLCONNECTED`, `CALLACTIVE`, `CALLDISCONNECTED`).
2. **Split Audio-to-Dial Transitions:** Actions that require playing an announcement before dialing (such as transferring to an operator) are intentionally split into **two separate procedures** (`GoToOperator` → `ev_media_done` → `ConnectToLocalOperator`). If `leg setup` were called immediately after `media play`, the gateway would cut the audio stream before the caller ever heard *"Transferring to an operator..."*.
3. **Multi-Tenant Separation:** All branch-specific settings (welcome prompts, extension length, masks, operator numbers, routing prefixes) are decoupled from the code and injected via Cisco IOS CLI `param` directives. One `.tcl` file on `bootflash:` can serve dozens of companies simultaneously.

---

## Detailed Procedure Breakdown (What, Why & How)

### 1. Initialization & Configuration Loading
* **`init`**
  * **What:** Cisco IOS service startup hook.
  * **Why:** Required by the Cisco TCL IVR 2.0 specification when registering a service, even if no global pre-call setup is needed.
* **`setCallVars`**
  * **What:** Initializes per-call variables and reads CLI `param` values (`name`, `operdn`, `prefix`, `length`, `go2GCC`, `welcome`, `pattern(1..N)`).
  * **Why:** Ensures every incoming call starts with clean counters (`currentTry = 0`, `maxTry = 2`, `waitingTime = 20`) and isolated buffers (`userBuffer = ""`).
  * **How:** Uses `infotag get cfg_avpair` to pull parameters from the IOS `application` config. It loops through numbered `pattern(1)`, `pattern(2)`... keys so admins can easily add multiple extension ranges without editing long strings (falling back to a comma-separated `pattern` parameter if numbered keys are absent).

### 2. Business Hours & Holiday Schedule Engine
* **`getDate`**
  * **What:** Determines whether the call arrived during active business hours (`workingTime = 1`) or after-hours (`workingTime = 0`).
  * **Why:** Prevents callers from ringing empty desks or waiting in queues outside office hours without needing external CUCM Time-of-Day routing partitions.
  * **How:** Reads the router's system UTC epoch (`clock seconds`), adds `+10800` seconds (`UTC+3`), and checks three conditions:
    1. **Weekends:** Saturday (`Sat`) and Sunday (`Sun`) set `workingTime = 0`.
    2. **Working Hours:** Any hour before `08:00` or from `18:00` onward sets `workingTime = 0`.
    3. **Public Holidays:** Checks `DD.MM` against a hardcoded list (`01.01–08.01`, `23.02`, `08.03`, `01.05`, `09.05`, `12.06`, `04.11`).

### 3. Call Answer & Prompt Playback
* **`PlayWelcome`**
  * **What:** Answers the incoming call leg (`leg setupack`, `leg proceeding`, `connect`) and branches based on `workingTime`.
  * **Why:** Establishes the two-way RTP audio path before playing prompts or listening for DTMF tones.
  * **How:**
    * **If `workingTime == 1`:** Enables asynchronous DTMF detection (`leg collectdigits` with `-e` event reporting) so the caller can interrupt the welcome greeting immediately by pressing a digit, then plays the company's `welcome` file.
    * **If `workingTime == 0`:** Switches FSM state to `CALLDISCONNECTED`, chains `welcome` + `noWorkingTime.au` + `goodbye.au` in a single `media play` command, and drops the call once playback finishes (`ev_media_done`).
* **`playTakeNumber`**
  * **What:** Prompts the caller to dial an internal extension and starts the input timeout timer.
  * **Why:** Guides the caller after the welcome message or after a failed dial attempt, while keeping the line alive with background Music on Hold (MoH).
  * **How:** Resets `userBuffer`, verifies `currentTry <= maxTry`, plays `takeNumber.au` alongside `-background music-on-hold.au`, and starts a 20-second named timer (`timer start named_timer 20 t1`). If `currentTry > maxTry`, it automatically diverts the caller to `GoToOperator`.

### 4. Real-Time Digit-by-Digit Validation
* **`ValidateCliPatterns`**
  * **What:** Dynamically translates Cisco dial-peer wildcard masks (like `2...` or `3[0-5]..`) into standard TCL regular expressions matching the current length of `userBuffer`.
  * **Why:** Standard fixed-length digit collection forces callers to type all 4 digits before finding out they made a typo on the first digit. Real-time validation catches wrong prefixes immediately.
  * **How:** Iterates character-by-character through each configured `pattern(i)` up to the current input length, converting `.` to `[0-9]` and preserving `[x-y]` ranges, then runs `regexp` against `userBuffer`. Returns `1` if at least one pattern still matches, or `0` if all patterns are violated.
* **`CheckDigitByDigit`**
  * **What:** Processes every single `ev_digit_end` DTMF event from the caller.
  * **Why:** Controls media interruption, validates input on the fly, and triggers call setup the exact millisecond the final valid digit is pressed.
  * **How:**
    * On the **first digit**, executes `media stop` to silence the welcome/instruction prompt immediately.
    * Appends the digit to `userBuffer` and calls `ValidateCliPatterns`.
    * **If invalid (`0`):** Stops timers and digit collection, plays `noExist.au`, increments `currentTry`, and moves to `TRYAGAIN` (re-prompting the caller).
    * **If valid (`1`) and `string length == lenToFix`:** Stops timers and digit collection, transitions to `CALLCONNECTED`, and calls `CheckCallersAndConnect`.

### 5. Caller ID Modification & Outbound Call Setup
* **`CheckCallersAndConnect`**
  * **What:** Inspects the caller's ANI (`leg_ani`), optionally rewrites the Caller ID display name, and places the outbound call to the internal extension.
  * **Why:** Allows internal IP phones (e.g., Cisco Unified CM) to display friendly labels like `Director(mobile)` or `Buhgalter(mobile)` when key executives call from personal cell phones.
  * **How:** Matches `leg_ani` against hardcoded mobile numbers, updates `callInfo(displayInfo)`, sets `callInfo(originationNum)` to `leg_ani`, and dials `${prefix}${userBuffer}` via `leg setup`.

### 6. Two-Stage Operator Transfer & Cleanup
* **`GoToOperator`** *(Stage 1: Preparation & Announcement)*
  * **What:** Halts active digit collection, stops background MoH, cancels timer `t1`, plays `toOperator.au`, and transitions to `CALLOPERATOR`.
  * **Why:** Ensures all previous media streams and timers are cleanly terminated before announcing the transfer, preventing overlapping audio or phantom timeouts during ringing.
* **`ConnectToLocalOperator`** *(Stage 2: Actual Dialing)*
  * **What:** Fires on `ev_media_done` after `toOperator.au` completes, dialing `${prefix}${operdn}` and moving to `CALLCONNECTED`.
  * **Why:** Guarantees the caller hears the entire transfer announcement before the gateway initiates SIP signaling to the receptionist's phone.
* **`AbortCall` & `DoNothing`**
  * **What:** `AbortCall` executes `call close` to tear down both call legs cleanly; `DoNothing` is a safe no-op handler for passive events like `ev_collectdigits_done`.

### 7. Outbound Call Status & Multi-Tier Failover
* **`CallIsConnect`**
  * **What:** Evaluates the result (`evt_status`) of any outbound `leg setup` attempt.
  * **Why:** Separates answered calls from busy/unanswered/non-existent extensions and decides whether to retry, escalate to a local operator, or fail over to a backup call center.
  * **How:** If `evt_status == "ls_000"` (call answered), moves to `CALLACTIVE`. Otherwise, inspects `fsm(state)` to determine whether the failed leg was an employee extension (`HandleEmployeeCallFailure`) or the local operator (`HandleOperatorCallFailure`).
* **`HandleEmployeeCallFailure`**
  * **What:** Handles busy, unanswered, or unassigned employee extensions.
  * **How:** Increments `currentTry`. Plays `noExist.au` if the gateway returned `ls_020` (unallocated number) or `noAnswer.au` for all other failures. If `currentTry <= maxTry`, transitions to `TRYAGAIN`; otherwise, escalates to `GoToOperator`.
* **`HandleOperatorCallFailure`**
  * **What:** Last-resort failover when the local operator does not answer or is busy.
  * **How:** Checks `go2GCC`. If set to `1`, plays `toGlobalCC.au` and dials the hardcoded backup call center (`09055555`). If `go2GCC == 0` (or if the backup CC also fails), plays `mailfunction.au` followed by `signal.au` and disconnects.
---

## CLI Configuration Parameters (`param`)

Configure these parameters under the `application` -> `service` block in Cisco IOS:

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `name` | String | Yes | Company or branch identifier printed in debug logs (`IVR - [name]`). |
| `operdn` | String | Yes | Local operator/receptionist extension number (without routing prefix). |
| `prefix` | String | Yes | Dial-peer routing prefix prepended to all internal extensions and `operdn`. |
| `length` | Integer | Yes | Exact number of digits expected for internal extensions (e.g., `3`, `4`, or `5`). |
| `go2GCC` | `0` / `1` | Yes | Enables (`1`) or disables (`0`) failover to the backup global call center (`09048455`) if the local operator fails. |
| `welcome` | Path | Yes | Full flash path to the company-specific welcome audio prompt. |
| `pattern(1)` ... `pattern(N)` | String | Yes | Numbered Cisco extension masks for real-time validation (e.g., `2...`, `3[0-5]..`). |
| `pattern` | String | Legacy | Optional comma-separated list of masks used only if `pattern(1)` is omitted. |

### Hardcoded Script Constants
* **Timezone Offset:** `UTC+3` (`+10800` seconds)
* **Business Hours:** Monday–Friday, `08:00` – `18:00`
* **Public Holidays (`DD.MM`):** `01.01–08.01`, `23.02`, `08.03`, `01.05`, `09.05`, `12.06`, `04.11`
* **Input Timeout (`waitingTime`):** `20` seconds (`timer t1`)
* **Max Retry Attempts (`maxTry`):** `2`
* **Backup Call Center (`globalCC`):** `09055555`

---

## Required Audio Prompts & Codec Rules

> [!IMPORTANT]
>
> 1. **All audio files MUST be recorded/converted strictly to G.711 u-law, 8 kHz, 8-bit, mono (`.au`).** Files in G.711 a-law, PCM, or MP3 will produce silence or cause media playback errors.
> 2. **Every inbound `dial-peer` invoking these IVR services MUST explicitly enforce `codec g711ulaw`.** Do not use a multi-codec `voice-class codec` list on IVR dial-peers, if the SIP trunk negotiates `g711alaw` or `g729`, Cisco IOS will fail to transcode the local `.au` prompt stream and drop the call or play dead air.
> 3. To convert text to speech, I use [this free service](https://luvvoice.com), registration is not required, and it doesn’t provide any special advantages for creating a few phrases.
> 4. Great free web tool for created in point 3 mp3 conversion to G711U [here](https://g711.org)


Store all shared system prompts in `bootflash:/ivr/prompts/`:

| File Path | Trigger Condition |
| :--- | :--- |
| `bootflash:/ivr/prompts/goodbye.au` | Played before disconnect after non-working hours announcement. |
| `bootflash:/ivr/prompts/noWorkingTime.au` | Played when a call arrives outside business hours or on holidays. |
| `bootflash:/ivr/prompts/takeNumber.au` | Prompts caller to dial an extension number. |
| `bootflash:/ivr/prompts/music-on-hold.au` | Background music played during `takeNumber.au`. |
| `bootflash:/ivr/prompts/busy.au` | Reserved busy prompt (initialized in `setCallVars`). |
| `bootflash:/ivr/prompts/noExist.au` | Played when entered digits violate CLI masks or gateway returns `ls_020`. |
| `bootflash:/ivr/prompts/toOperator.au` | Played before transferring the call to the local operator. |
| `bootflash:/ivr/prompts/noAnswer.au` | Played when the dialed extension does not answer or is busy. |
| `bootflash:/ivr/prompts/toGlobalCC.au` | Played before failover transfer to the backup call center. |
| `bootflash:/ivr/prompts/mailfunction.au` | Played on critical failure when both local operator and backup CC fail *(note filename spelling in script)*. |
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

Because all company-specific parameters are supplied via CLI, **a single `.tcl` script file can serve multiple companies or branches simultaneously** without duplicating code. However, all the `pattern`\`s specified in the services must be achievable, check your dial plan to begin with.

Below is a production configuration hosting **three independent companies** on the same voice gateway:

```cisco
application
 ! --- Company Alpha: Main Office (4-digit extensions, GCC failover enabled) ---
 service ivr-company-a bootflash:/ivr/vm.tcl
  param name CompanyAlpha
  param operdn 1000
  param prefix 881
  param length 4
  param go2GCC 1
  param welcome bootflash:/ivr/prompts/alpha_welcome.au
  param pattern(1) 2...
  param pattern(2) 3[0-5]..
 !
 ! --- Company Beta: Regional Branch (3-digit extensions, GCC failover disabled) ---
 service ivr-company-b bootflash:/ivr/vm.tcl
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
 service ivr-company-c bootflash:/ivr/vm.tcl
  param name CompanyGamma
  param operdn 70000
  param prefix 883
  param length 5
  param go2GCC 1
  param welcome bootflash:/ivr/prompts/gamma_welcome.au
  param pattern(1) 7[1-4]...
 !
!
! --- Inbound Dial-Peers (Must explicitly enforce codec g711ulaw) ---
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
