# PartyLingo

Multilingual chat for FFXIV on Windows x64 with Dalamud API 15. The plugin includes channel tabs, a private inbox, a separate Party window and optional translation into English or Lithuanian. The interface is in English.

[Square Enix prohibits third-party tools](https://na.finalfantasyxiv.com/lodestone/topics/detail/36c4d699763603fadd2e61482b0c5d56cb2e4547). Using this unofficial plugin can put your game account at risk.

## Install

Copy this repository URL into Dalamud.

```text
https://raw.githubusercontent.com/abchecker/PartyLingo/main/repo.json
```

1. If you previously installed the ZIP manually, disable the PartyLingo dev plugin in `/xlplugins`. Remove its DLL entry from **Dev Plugin Locations** in `/xlsettings` and save. Avoid loading two copies.
2. Open `/xlsettings` and go to **Experimental → Custom Plugin Repositories**.
3. Paste the URL above into the empty repository field, click **+**, make sure the new entry is checked and click **Save**.
4. Open `/xlplugins`, search **All Plugins** for **PartyLingo**, click **Install** and make sure the plugin is enabled. If it is missing, reopen the installer and check that your Dalamud version supports API 15.

## Automatic updates

Keep the repository enabled. In `/xlplugins`, right-click the installed **PartyLingo** entry and select **Always auto-update**. Check **Auto-Updates** in `/xlsettings` for your global policy and per-plugin overrides.

**Only notify me of new updates** and **Auto-update main repository plugins** can prevent automatic installation from this custom repository. **Auto-update all plugins** includes every enabled third-party repository, so choose it only if you trust all of them. Save your settings.

Dalamud installs eligible updates at startup. While playing, use the update button in `/xlplugins` to install a new version immediately when available. Future versions appear when the publisher updates this repository's manifest. You only need to add the URL once.

## First use

1. Type `/partylingo`. Select **Continue with ChatGPT** to connect your own eligible plan, or select **OpenRouter Free** and authorize your own OpenRouter account. No credentials are bundled. Provider eligibility, quotas and model availability apply.
2. Run `/partylingo demo`. The demo cannot send to other players. When signed in, it uses a real translation request. Offline, it shows a sample response.
3. In **Settings**, enable incoming translation only for the channels you want. Select English or Lithuanian under **Read in**. Leave **Preview before sending** enabled and check the recipient, translation and meaning. **YES** sends and **NO** returns to editing.

## Controls and privacy

- `/partylingo main` opens the main window. `/partylingo native` restores the game chat. Right-click a player name in General or Party to open a Tell.
- Native chat stays visible by default. Automatic incoming translation and saved chat history start off. Private Tells can appear in both the DM window and General.
- When AI is enabled, submitting a draft sends it to the selected service, even on channels without incoming translation. Selected incoming messages and up to eight recent lines of context can go to the provider and its model hosts. Name masking is partial. Avoid sensitive information. Translation errors are possible.
- OpenRouter uses free model IDs and zero price limits. Free models can change. The Tools tab controls free model fallback, known languages, reaction filtering, immediate repeats and reply style. Language detection still uses a request.
- Optional ChatTranslated retry is off by default. Right-click a failed public Say, Shout or Yell badge to use that plugin's provider and billing settings if enabled. No DM history is passed to that plugin.
- Account files and optional history are protected for the current Windows user in the plugin configuration directory. Preferences and custom style are local plain text. Never share this directory. Sign out of ChatGPT or disconnect OpenRouter before removal. Revoke OpenRouter access in its key settings.

## Manual download

[Download the latest release](https://github.com/abchecker/PartyLingo/releases/latest) if you need the ZIP. A manual dev installation does not receive repository updates. Dependency license notices are included in the archive.
