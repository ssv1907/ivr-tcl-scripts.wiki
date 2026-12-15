## Required Audio Prompts & Codec Rules for Cisco Routers

> [!IMPORTANT]
>
> 1. **All audio files MUST be recorded/converted strictly to G.711 u-law, 8 kHz, 8-bit, mono (`.au`).** Files in G.711 a-law, PCM, or MP3 will produce silence or cause media playback errors.
> 2. **Every inbound `dial-peer` invoking these IVR services MUST explicitly enforce `codec g711ulaw`.** Do not use a multi-codec `voice-class codec` list on IVR dial-peers, if the SIP trunk negotiates `g711alaw` or `g729`, Cisco IOS will fail to transcode the local `.au` prompt stream and drop the call or play dead air.
> 3. To convert text to speech, I use [this free service](https://luvvoice.com), registration is not required, and it doesn’t provide any special advantages for creating a few phrases.
> 4. Great free web tool for created in point 3 mp3 conversion to G711U [here](https://g711.org)

---

## Reload service after change settings or script code

 - `call application voice load ivr_company`

## Debug service

 - `debug voip application script`

 -  OFF debug: `undebug all`

## Output to the console

 ON: `term mon` and press Enter

 OFF: `term def mon` and press Enter

 
