# Hybrid DTMF Menu & Direct Extension IVR (`vm-menu.tcl`)

An advanced, 24/7-capable TCL IVR (Auto-Attendant) script for Cisco IOS and IOS-XE voice gateways (ISR, ASR, CSR 1000v / C8000v). It seamlessly combines **single-digit DTMF menu navigation** (`0`, `2–9`) with **multi-digit direct extension dialing** (`pattern(1..N)`), automatically isolating employee number prefixes from menu keys and applying differentiated day/night routing rules per department.

---

## Key Differences from the Direct-Dial Script

1. **24/7 Menu Entry (`PlayWelcome`):** Unlike the basic script that disconnects immediately after hours, this script admits callers **24/7** into `TRYING` mode and plays a three-prompt chain (`welcome.au` + `takeNumberAndSecretary.au` + `menu.au`), allowing callers to reach 24/7 departments (e.g., buttons `2` and `6`) at night.
2. **Automatic Prefix Isolation (`IsEmployeeStart` / `IsEmployeePrefix`):** Dynamically inspects the first digit of all CLI `pattern(X)` masks. If a pressed digit matches the leading digit of an employee extension mask (e.g., `1...`), the script collects all `length` digits; otherwise, it immediately triggers single-digit DTMF menu routing (`HandleMenuRouting`).
3. **Granular Day/Night Routing Matrix (`HandleMenuRouting`):** Supports three distinct after-hours behaviors per menu option:
   * **24/7 Active Destinations** (e.g., buttons `2` and `6` route to `0026835` / `0026817` day and night).
   * **Standard Office Hours (`08:00–20:00`)** — marker `"1"` plays `noWorkingTime.au` + `goodbye.au` after hours.
   * **Duty / Dispatch Services (`08:00–20:00`)** — marker `"2"` plays a dedicated `noWorkingTime0820.au` + `goodbye.au` prompt after hours.
4. **Time-Aware Operator Timeout (`ConnectToLocalOperator`):** During working hours (`08:00–20:00`), a 20-second input timeout transfers the caller to the local secretary; after hours, it plays `noWorkingTime.au` + `goodbye.au` and disconnects cleanly.

---

## Detailed Procedure Breakdown (What, Why & How)

### 1. Initialization & Configuration Loading
* **`init` & `setCallVars`**
  * **What:** Initializes per-call state variables (`numbers(...)`), reads CLI parameters (`name`, `operdn`, `prefix`, `length`, `go2GCC`, `welcome`, `menu`, `pattern(1..N)`), and sets audio paths on `bootflash:`.
  * **Why:** Decouples business logic from company-specific numbers and prompts, allowing multiple companies to share one `.tcl` file.
  * **How:** Uses `infotag` / `param read` to load numbered masks (`pattern(1)`...`pattern(N)`) into `numbers(savedPatternsList)` (with comma-separated fallback). Sets `globalCC` to `"09055555"` and adds the new `prompt(menu)` parameter plus `noWorkingTime0820.au`.

### 2. Extended Business Hours & Holiday Engine (`08:00 – 20:00`)
* **`getDate`**
  * **What:** Calculates Moscow local time (`UTC+3`) in total minutes from midnight (`current_total_minutes`) and sets `workingTime` (`1` or `0`).
  * **Why:** Evaluates exact minute boundaries (`480` min = `08:00`, `1200` min = `20:00`), weekends (`Saturday`, `Sunday`), and an expanded holiday calendar (`01.01–10.01`, `21.02–23.02`, `06.03–08.03`, `01.05–03.05`, `08.05–10.05`, `12.06–14.06`, `04.11`, `31.12`).
  * **How:** Unlike the basic script, `workingTime` does **not** block entry at `PlayWelcome`; instead, it acts as a decision flag inside `HandleMenuRouting`, `CheckDigitByDigit`, and `ConnectToLocalOperator`.

### 3. 24/7 Call Entry & Chained Prompt Playback
* **`PlayWelcome`**
  * **What:** Answers the call (`setupack`, `proceeding`, `connect`), sets FSM directly to `TRYING`, enables DTMF reporting (`leg collectdigits`), and plays three prompts sequentially: `$prompt(welcome) $prompt(takeNumber) $prompt(menu)`.
  * **Why:** Placing the FSM in `TRYING` immediately allows the caller to interrupt any of the three prompts (`interruptPrompt = true`) by pressing a menu button or dialing an extension at any time.
* **`playTakeNumber`**
  * **What:** Resets `userBuffer`, enforces `TRYING` state, and manages the 20-second wait timer (`t1`) with Music on Hold (`music-on-hold.au`).
  * **How:** On the initial transition after the 3 prompts finish (`currentTry == 0`), it plays only `music-on-hold.au` so the caller isn't forced to listen to the instructions a second time. On retry attempts (`currentTry >= 1`), it plays `takeNumberAndSecretary.au` followed by `music-on-hold.au`. Once `currentTry > maxTry` (`2`), it escalates to `GoToOperator`.

### 4. Prefix Isolation, Pattern Validation & Menu Routing
* **`IsEmployeeStart` & `IsEmployeePrefix`**
  * **What:** Checks whether the first digit in `userBuffer` matches the starting digit (or `[x-y]` range) of any configured `pattern(X)` mask in CLI.
  * **Why:** Prevents collisions between single-digit menu options and multi-digit internal extensions without requiring callers to press `#` or wait for an inter-digit timeout.
* **`ValidateCliPatterns`**
  * **What:** Validates multi-digit employee input against `numbers(savedPatternsList)` by translating `.` into `\d` and preserving `[x-y]` character classes.
* **`HandleMenuRouting`**
  * **What:** Maps single-digit menu presses (`0`, `2–9`) to internal extensions or external numbers, applying day/night conditional logic (`workingTime`).
  * **How:**
    * Evaluates `switch $current_buffer` to pick either the daytime number or an after-hours action (`24/7 number`, marker `"1"` for standard office closure, or marker `"2"` for `08:00–20:00` duty closure).
    * Automatically prepends `$numbers(prefix)` **only** when the target number's length equals `$numbers(lenToFix)` (e.g., 4-digit internal extensions like `2611` become `${prefix}2611`, while 7-digit external/service numbers like `0026835` are dialed as-is).
* **`CheckDigitByDigit`**
  * **What:** Central DTMF event handler (`ev_digit_end`).
  * **How:** Stops audio playback on the first digit (`current_len == 1`). If `IsEmployeePrefix` returns `1`, it waits until `lenToFix` digits are collected, validates against `ValidateCliPatterns`, blocks employee dialing if `workingTime == 0`, and connects via `CheckCallersAndConnect`. If `IsEmployeePrefix` returns `0`, it immediately delegates to `HandleMenuRouting`.

### 5. Operator Transfer, ANI Override & Failover
* **`GoToOperator` & `ConnectToLocalOperator`**
  * **What:** Two-stage timeout handler. `GoToOperator` plays `toSecretary.au` (`CALLOPERATOR`); once finished (`ev_media_done`), `ConnectToLocalOperator` dials `${prefix}${operator}` during working hours (`workingTime == 1`) or plays `noWorkingTime.au` + `goodbye.au` and hangs up at night (`workingTime == 0`).
* **`CheckCallersAndConnect` & `CallIsConnect` / `HandleEmployeeCallFailure` / `HandleOperatorCallFailure`**
  * **What:** Rewrites `displayInfo` for VIP mobile ANIs (`9120000000`, `9130000000`), monitors outbound call setup (`ls_000` = connected, `ls_020` = unallocated), retries failed employee calls up to `maxTry`, and fails over from the local operator to `globalCC` (`0905555`) when `go2GCC == 1`.
---

## DTMF Menu Routing Matrix (`HandleMenuRouting`)

Single-digit presses (`0`, `2–9`) are routed according to the day/night rules below. Internal extensions (matching `length`) automatically receive `$numbers(prefix)`, whereas external/trunk numbers are dialed directly:

| DTMF Key | Working Hours (`08:00–20:00` Mon–Fri) | Non-Working Hours / Weekends / Holidays |
| :--- | :--- | :--- |
| **`0`** | Routes to local operator (`operdn`) | Plays `noWorkingTime.au` + `goodbye.au` -> Disconnect |
| **`2`** | Routes to `1022835` (24/7 line) | Routes to `1022835` (24/7 active) |
| **`3`** | Routes to `1112` (`${prefix}2612`) | Plays `noWorkingTime.au` + `goodbye.au` -> Disconnect |
| **`4`** | Routes to `1210` (`${prefix}2610`) | Plays `noWorkingTime.au` + `goodbye.au` -> Disconnect |
| **`5`** | Routes to `1611` (`${prefix}2611`) | Plays `noWorkingTime0820.au` + `goodbye.au` -> Disconnect |
| **`6`** | Routes to `1022835` (24/7 line) | Routes to `1022835` (24/7 active) |
| **`7`** | Routes to `1313` (`${prefix}2613`) | Plays `noWorkingTime.au` + `goodbye.au` -> Disconnect |
| **`8`** | Routes to `1258` (`${prefix}2558`) | Plays `noWorkingTime0820.au` + `goodbye.au` -> Disconnect |
| **`9`** | Routes to `1022835` (External / Dispatch) | Plays `noWorkingTime0820.au` + `goodbye.au` -> Disconnect |
| **Other** | Plays `noExist.au` -> Returns to `TRYAGAIN` | Plays `noExist.au` -> Returns to `TRYAGAIN` |

---

## CLI Configuration Parameters (`param`)

Configure these parameters under the `application` -> `service` section in Cisco IOS:

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `name` | String | Yes | Company or branch identifier printed in debug logs (`IVR - [name]`). |
| `operdn` | String | Yes | Local operator/secretary extension number (without routing prefix). |
| `prefix` | String | Yes | Dial-peer routing prefix prepended to internal extensions and `operdn`. |
| `length` | Integer | Yes | Exact digit count for internal employee extensions (e.g., `4`). |
| `go2GCC` | `0` / `1` | Yes | Enables (`1`) or disables (`0`) failover to `globalCC` (`090555 `) when the local operator is unavailable. |
| `welcome` | Path | Yes | Full flash path to the company greeting prompt. |
| `menu` | Path | Yes | Full flash path to the DTMF menu options announcement (`menu.au`). |
| `pattern(1)` ... `pattern(N)` | String | Yes | Numbered Cisco masks for employee extensions (e.g., `1...`). **Crucial:** Leading digits of these masks automatically reserve those keys for multi-digit dialing instead of single-digit menu buttons. |

### Hardcoded Script Constants
* **Timezone Offset:** `UTC+3` (`+10800` seconds)
* **Business Hours:** Monday–Friday, `08:00` – `20:00` (`480` to `1200` minutes)
* **Public Holidays (`DD.MM`):** `01.01–10.01`, `21.02–23.02`, `06.03–08.03`, `01.05–03.05`, `08.05–10.05`, `12.06–14.06`, `04.11`, `31.12`
* **Input Timeout (`waitingTime`):** `20` seconds (`timer t1`)
* **Max Retry Attempts (`maxTry`):** `2`
* **Backup Call Center (`globalCC`):** `0026817`

---

## Required Audio Prompts & Codec Rules

> [!IMPORTANT]
> **Strict Codec Requirement (`g711ulaw` Only):**
> Cisco IOS TCL IVR media engine natively plays `.au` files encoded in **G.711 u-law**.
>
> 1. **All audio files MUST be recorded/converted strictly to G.711 u-law, 8 kHz, 8-bit, mono (`.au`).** Files in G.711 a-law, PCM, or MP3 will cause silence or playback failure.
> 2. **Every inbound `dial-peer` invoking these IVR services MUST explicitly enforce `codec g711ulaw`.** Do not use a multi-codec `voice-class codec` list on IVR dial-peers—negotiating `g711alaw` or `g729` will prevent local `.au` prompt playback.
> 3. To convert text to speech, I use [this free service](https://luvvoice.com), registration is not required, and it doesn’t provide any special advantages for creating a few phrases.
> 4. Great free web tool for created in point 3 mp3 conversion to G711U [here](https://g711.org)

Store all shared system prompts in `bootflash:/ivr/prompts/`:

| File Path | Trigger Condition |
| :--- | :--- |
| `bootflash:/ivr/prompts/takeNumberAndSecretary.au` | Played after `welcome.au` and on retry attempts (`currentTry >= 1`). |
| `bootflash:/ivr/prompts/music-on-hold.au` | Hold music played while waiting for caller DTMF input (`t1`). |
| `bootflash:/ivr/prompts/noWorkingTime.au` | Standard after-hours announcement (`08:00–20:00` office departments). |
| `bootflash:/ivr/prompts/noWorkingTime0820.au` | Dedicated after-hours announcement for `08:00–20:00` duty services (`5`, `8`, `9`). |
| `bootflash:/ivr/prompts/goodbye.au` | Played before call disconnect after non-working hours announcements. |
| `bootflash:/ivr/prompts/noExist.au` | Played on invalid DTMF keys, mask mismatch, or `ls_020` unallocated number. |
| `bootflash:/ivr/prompts/toSecretary.au` | Played before transferring to the local secretary/operator. |
| `bootflash:/ivr/prompts/noAnswer.au` | Played when a dialed employee extension is busy or does not answer. |
| `bootflash:/ivr/prompts/toGlobalCC.au` | Played before failover transfer to the backup call center (`0026817`). |
| `bootflash:/ivr/prompts/mailfunction.au` | Played on critical failure when both local operator and backup CC fail. |
| `bootflash:/ivr/prompts/signal.au` | Follow-up tone played after `mailfunction.au` before disconnect. |

---

## Finite State Machine (FSM) Transitions

```text
[CALLCOMES]
   ├── ev_setup_indication ──> PlayWelcome() ───────────────> [TRYING]
   └── ev_disconnected ──────> AbortCall() ─────────────────> [CALLDISCONNECTED]

[TRYING]
   ├── ev_media_done ────────> playTakeNumber() (MoH + 20s) > [TRYING]
   ├── ev_digit_end ─────────> CheckDigitByDigit()
   │                             ├── (Menu button 0,2-9) ───> [CALLCONNECTED] / [CALLDISCONNECTED]
   │                             ├── (Valid extension) ─────> [CALLCONNECTED]
   │                             └── (Invalid / After-hours) > [TRYAGAIN] / [CALLDISCONNECTED]
   ├── ev_named_timer (20s) ─> GoToOperator() ──────────────> [CALLOPERATOR]
   └── ev_collectdigits_done > DoNothing()

[TRYAGAIN]
   └── ev_media_done ────────> playTakeNumber() ────────────> [TRYING]

[CALLOPERATOR]
   └── ev_media_done ────────> ConnectToLocalOperator()
                                 ├── (Working hours) ───────> [CALLCONNECTED]
                                 └── (After hours) ─────────> [CALLDISCONNECTED]

[CALLCONNECTED]
   └── ev_setup_done ────────> CallIsConnect()
                                 ├── (ls_000 Answered) ──────> [CALLACTIVE]
                                 ├── (Employee fail <= max) ─> [TRYAGAIN]
                                 ├── (Employee fail > max) ──> [CALLOPERATOR]
                                 ├── (Operator fail + GCC) ──> [CALLCONNECTED]
                                 └── (Critical fail) ────────> [CALLDISCONNECTED]

[CALLACTIVE]
   └── ev_disconnected ──────> AbortCall() ─────────────────> [CALLDISCONNECTED]

[CALLDISCONNECTED]
   └── ev_media_done / ev_disconnected / ev_disconnect_done ─> AbortCall()
```

---

## Multi-Tenant Cisco IOS Configuration Example

```cisco
application
 ! --- Company Alpha: Hybrid Menu + 2xxx Extensions ---
 service ivr-menu-alpha bootflash:/ivr/vm-menu.tcl
  param name CompanyAlpha
  param operdn 1000
  param prefix 881
  param length 4
  param go2GCC 1
  param welcome bootflash:/ivr/prompts/alpha_welcome.au
  param menu bootflash:/ivr/prompts/alpha_menu.au
  param pattern(1) 1...
 !
!
! --- Inbound Dial-Peers (Must explicitly enforce codec g711ulaw) ---
dial-peer voice 201 voip
 description Inbound DID for Company Alpha Menu IVR
 service ivr-menu-alpha
 session protocol sipv2
 incoming called-number 74954444444
 codec g711ulaw
 dtmf-relay rtp-nte
 no vad
!

```
