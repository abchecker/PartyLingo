# PartyLingo

Multilingual chat for FFXIV on Windows x64 with Dalamud API 15. The plugin includes channel tabs, a private inbox, a separate Party window and optional translation into your preferred language. The interface is in English.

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

1. Open `/partylingo` and choose a translation provider. Use your own eligible ChatGPT account, OpenRouter Free or Microsoft Azure Translator. Sign-in, model access and quotas depend on the provider. Azure requires your own key and can incur charges.
2. Choose your reading language and channels. Keep **Preview before sending** on until you are comfortable with translations. Check the recipient and message before confirming.
3. Try `/partylingo demo`. It cannot send messages to players. With a provider connected it can make real translation requests.

## Optional Link to Host

Only use this on your own devices with a host you control. The host software and credentials are not part of this download. Existing paired devices do not need a new code.

1. With your host online, open the private control panel. Add a device, give it a unique name and generate a code.
2. Select **Link to Host** in PartyLingo. You can customize your reading language and channels before connecting.
3. Paste the 16 digits and click **Connect**. No invitation file or second confirmation is needed. Check the device name in your panel.

Treat the code like a password. The first device to redeem it receives access. It expires after five minutes or five incorrect entries. Generating a new code replaces the previous one. Cancel unused codes and block unexpected devices immediately. Pairing contacts the host's online service and saves a protected credential under the current Windows user.

OpenRouter Free can be connected before or after linking. Backup is optional and needs explicit consent on each device. When the relay reports the host offline, a red banner opens translation settings. Without backup you can review and send your original text. Amber indicates free backup is active. Translated drafts require confirmation during backup. PartyLingo checks for reconnection automatically.

## Controls and privacy

- `/partylingo main` opens chat. `/partylingo native` restores native chat. Use `/xlplugins` to update manually.
- Selected messages, drafts and recent conversation context can be sent to the chosen provider. Linked devices route translations through the paired host, which can read that text and send it to its AI provider. Name masking is partial. Avoid sensitive content.
- Free backup sends the current message or draft without conversation history. It requests zero-price routing and excludes providers that declare data collection. Availability and rate limits vary. The regular OpenRouter mode may use providers that retain text.
- Optional chat history and account credentials are stored locally under the current Windows user. Settings can include personal information. Do not share your configuration folder.
- If you previously installed a dev build, keep a private backup of your settings before switching. Install only one copy.

## Manual download

[Download the latest release](https://github.com/abchecker/PartyLingo/releases/latest) if you need the ZIP. Manual dev installations do not receive repository updates. Dependency notices are included in the archive.

