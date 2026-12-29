# PartyLingo

A Windows x64 chat plugin for FFXIV. Requires Dalamud API 15. Includes channel tabs, a tabbed DM inbox, an optional Party window, English or Lithuanian reading modes and per-conversation replies. The interface is in English.

[Square Enix prohibits third-party tools](https://na.finalfantasyxiv.com/lodestone/topics/detail/36c4d699763603fadd2e61482b0c5d56cb2e4547). Using this unofficial plugin can put your game account at risk.

## Install

1. [Download PartyLingo for Windows x64](https://github.com/abchecker`/PartyLingo`/releases/download/v0.3.0.0`/PartyLingo`-0.3.0.0-win-x64.zip). Extract all files to a private, writable folder. Keep the DLLs together.
2. In FFXIV, open `/xlsettings` and go to Experimental > Dev Plugin Locations. Add the full path to `PartyLingo.dll` and save.
3. Open `/xlplugins`, scan dev plugins and enable PartyLingo. Do not load two copies.
4. Type `/partylingo` and select Continue with ChatGPT to connect your own eligible plan. Alternatively choose OpenRouter Free and authorize your own OpenRouter account. No credentials are bundled. Provider eligibility, privacy settings, quotas and model availability apply.
5. Run `/partylingo demo`. It cannot send to other players. When signed in, the demo uses a real translation request. When offline, it shows a sample response.
6. Under Settings, turn on incoming translation only for the channels you want. Set Read in to English or Lithuanian. Leave Preview before sending enabled and check each recipient and translation. YES sends and NO returns to editing.

## Controls and privacy

- `/partylingo main` opens the main window. `/partylingo native` restores the game chat. Right-click a name in General or Party to open a Tell.
- The native chat stays visible by default. Automatic incoming translation and saved chat history start off. The plugin can display private Tells in its own DM window and General.
- When AI is enabled, submitting your draft sends it to the selected service, even on channels without incoming translation. Selected incoming messages and up to eight recent lines of context can go to the provider and its model hosts. Name masking is partial. Avoid private or sensitive information. Translation errors are possible.
- OpenRouter uses free model IDs and zero price limits. Free models can change. The Tools tab controls free model fallback, known languages, reaction filtering, immediate repeats and reply style. Known language detection still uses a request.
- Optional ChatTranslated retry is off by default. Right-click a failed public Say, Shout or Yell badge to use that plugin's provider and billing settings if enabled. No DM history is passed to that plugin.
- Account files and optional history are protected for the current Windows user in the plugin configuration directory. Preferences and custom style are local plain text. Never share this directory. Sign out of ChatGPT or disconnect OpenRouter before removal. Revoke OpenRouter access in its key settings.
- Disable the plugin before replacing the extracted files or removing the dev plugin entry.

This is a binary distribution. Dependency license notices are included in the archive.
