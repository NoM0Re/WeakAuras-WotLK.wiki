Great, I see what you’re aiming for 🙌 — your draft already merges **nameplates** and **TTS**, but it has a few structural issues (like TTS APIs nested under “Uses modern WoW Retail API nameplate functions”).

Here’s a **cleaned-up, final wiki version** that keeps both parts consistent and easy to read:

---

## What is awesome\_wotlk?

**awesome\_wotlk** is a patch that adds modern retail-style nameplate API behavior and Text-to-Speech (TTS) to World of Warcraft **WotLK 3.3.5**.

---

## What does awesome\_wotlk do?

* **Nameplates**

  * Adds improved nameplate sorting
  * Uses modern WoW Retail API nameplate functions such as:

    * `C_NamePlate.GetNamePlates`
    * `C_NamePlate.GetNamePlateForUnit`
  * Listens to new events:

    * `NAME_PLATE_CREATED`
    * `NAME_PLATE_UNIT_ADDED`
    * `NAME_PLATE_UNIT_REMOVED`
  * Introduces new CVars like `nameplateDistance` to better control nameplate visibility and distance

* **Text-to-Speech (TTS)**

  * Integrates Windows SAPI TTS, making it possible to output spoken messages from addons
  * Provides new APIs, settings, events, and CVars

  **APIs**

  * `C_VoiceChat.SpeakText`
  * `C_VoiceChat.StopSpeakingText`
  * `C_VoiceChat.GetTtsVoices`
  * `C_VoiceChat.GetRemoteTtsVoices`
  * `C_TTSSettings.GetSpeechRate` / `C_TTSSettings.SetSpeechRate`
  * `C_TTSSettings.GetSpeechVolume` / `C_TTSSettings.SetSpeechVolume`
  * `C_TTSSettings.GetSpeechVoiceID`
  * `C_TTSSettings.GetVoiceOptionName`
  * `C_TTSSettings.SetVoiceOption` / `C_TTSSettings.SetVoiceOptionByName`
  * `C_TTSSettings.SetDefaultSettings`
  * `C_TTSSettings.RefreshVoices`

  **Events**

  * `VOICE_CHAT_TTS_PLAYBACK_STARTED`
  * `VOICE_CHAT_TTS_PLAYBACK_FINISHED`
  * `VOICE_CHAT_TTS_PLAYBACK_FAILED`
  * `VOICE_CHAT_TTS_VOICES_UPDATE`

  **CVars**

  * `ttsVoice`
  * `ttsSpeed`
  * `ttsVolume`

---

## How are nameplates handled without awesome\_wotlk?

Without this patch, addons rely on very inefficient methods to find nameplates.
They iterate through all existing frames every 0.5 seconds to locate nameplates, which is extremely inefficient. Additionally, you only get the nameplate frame object itself, but cannot use nameplate units with other WoW API functions like `UnitName("nameplate1")`.

---

## WeakAuras Integration

When this patch is enabled, **WeakAuras** adds the improved nameplate system and additional functionality, including TTS output for custom alerts.

---

## That’s not all it can do:

For more details, see:
[awesome\_wotlk Details](https://github.com/FrostAtom/awesome_wotlk/tree/main?tab=readme-ov-file#details)

---

## Download & Installation

Can be found here: https://github.com/someweirdhuman/awesome_wotlk?tab=readme-ov-file#installation

---

## Important Notes / Troubleshooting

* The WoW executable must be named one of the following (not case insensitive):

  * `wow.exe`
  * `WowCircle.exe`
  * `run.exe`
* Some private servers block executable modifications, which prevents the patch from working. This is a server limitation.
