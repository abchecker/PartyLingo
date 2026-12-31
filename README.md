# 🌍 PartyLingo – Play Together, Speak Freely

**Version 0.4.0.31** · FFXIV · Windows x64 · Dalamud API 15 · English interface

PartyLingo translates FFXIV chat as you play. Read messages in your preferred language, write replies in your own words and preview the translation before you send it. You can follow raid instructions in party chat, catch up with your Free Company or stay in character during roleplay without switching windows to copy and paste messages.

[Jump to installation](#install) · [Privacy](#privacy)

## ✨ What you can do with PartyLingo

- **Translate the channels you choose.** Turn on automatic translation for Party and private Tells while keeping other channels in their original language.
- **Follow the conversation.** AI translation can use recent messages to interpret short replies, slang and jokes. Choose which languages you already understand to keep them untranslated.
- **Give your character a voice.** Choose Natural, Friendly, Flirt, Posh, Strong or Stoic for outgoing AI translations. Try Posh for a formal introduction or Stoic for a terse reply.
- **Keep conversations organized.** Use a private inbox, a separate Party window and customizable channel tabs. Pin windows and adjust transparency to fit your HUD.
- **Notice when someone interacts with you.** Get alerts when another player targets you or directs an emote at you. Check the activity log if you missed it.
- **Remember the little things.** Save likes, dislikes, wishes and dreams in local RP profiles. When a friend mentions a mount they want, you can save the idea for their next nameday.

## 🔌 Choose how you translate

Use your own **ChatGPT** plan, **OpenRouter Free** account or **Microsoft Azure Translator** key. If you play on multiple PCs, **Link to Host** lets you pair another computer with a one-time code. You can also enable free backup translation on each linked PC.

Optional chat history stays on your computer. Translation sends selected text to your provider or paired host. See [Privacy](#privacy) for details.

[Square Enix prohibits third-party tools](https://na.finalfantasyxiv.com/lodestone/topics/detail/36c4d699763603fadd2e61482b0c5d56cb2e4547). Using this unofficial plugin can put your game account at risk.

## Install

### 1. Add the repository

Open `/xlsettings` and go to **Experimental → Custom Plugin Repositories**. Paste this URL into the empty field.

```text
https://raw.githubusercontent.com/abchecker/PartyLingo/main/repo.json
```

Click **+**, check the new entry and click **Save**.

### 2. Install PartyLingo

If you installed a ZIP manually, back up your settings privately, disable the dev plugin in `/xlplugins` and remove its DLL from **Dev Plugin Locations** in `/xlsettings`. Keep only one copy enabled.

1. Type `/xlplugins` in-game.
2. Under **All Plugins**, search for **PartyLingo**.
3. Click **Install** and make sure the plugin is enabled.
4. Right-click **PartyLingo** and select **Always auto-update**.

Already installed through this repository? Use the update button in `/xlplugins`. You only need to add the repository once.

### 3. Choose your translation provider

Type `/partylingo` and choose a provider.

| Provider | What you need |
| --- | --- |
| **ChatGPT** | Your own eligible ChatGPT plan |
| **OpenRouter Free** | Your own OpenRouter account for free models, subject to availability and limits |
| **Microsoft Azure** | Your Azure Translator key and region. Charges may apply. |
| **Link to Host** | A one-time code from your own host. No separate ChatGPT sign-in on the linked PC. |

Choose your reading language and channels. Keep **Preview before sending** enabled while getting started. Check the recipient, translation and meaning before you send.

> **When translation is off or paused in Control Panel, pressing Enter sends your original text immediately**, even with translation preview enabled. Channels set to **As typed** also send immediately. If the game rejects your input before sending, the draft stays editable. Standalone punctuation like `>` and `<3` is supported. If the host connection is lost without backup, PartyLingo still asks before sending the original.

### 4. Link to Host (optional)

Use this option only on your own devices with a host you control. Already linked? Your existing connection carries over.

1. With your host online, open its private **Control Panel**.
2. Add a device, give it a unique name and generate a **16-digit code**.
3. On the other PC, open `/partylingo` and select **Link to Host**.
4. If you want to change your defaults, select **Customize language and channels**.
5. Paste the code and click **Connect**. Check that the device appears under the name you chose.

No invitation file or second approval is required. The host software and credentials are separate from the public download.

> **Keep the code private.** The first device to redeem it gets access. The code works once and expires after five minutes or five incorrect attempts. Generating another code replaces the previous one. Cancel unused codes and block any device you do not recognize.

### 5. Set up free backup translation (recommended)

You can connect OpenRouter Free before or after linking. **Enable backup separately on each PC** where you want it.

1. Open **Link to Host** and find **When Main is offline**.
2. If needed, click **Sign in to OpenRouter for backup** and finish signing in through your browser.
3. Select **I agree to use OpenRouter Free on this PC**. You can turn it off later with **Disable backup**.

| Host status | What happens |
| --- | --- |
| 🟢 Online | PartyLingo uses your host and reconnects automatically when it comes back. |
| 🟠 Offline with backup active | OpenRouter Free translates the current message or draft. Review each translated reply before sending. |
| 🔴 Connection lost without a working backup | Chat stays in the original language. Click the red banner in **General** to open settings. You can review and send the original text. |

Backup starts when the relay reports the host offline. It does not bypass a pause, block or usage limit.

## 💬 Useful commands

| Command | Function |
| --- | --- |
| `/partylingo` | Open settings |
| `/partylingo main` | Open the main chat window |
| `/partylingo demo` | Test translation without sending anything to players. A connected provider may use a real request. |
| `/partylingo native` | Restore the original game chat |

## 🔄 Automatic updates

Keep the repository enabled and check **Auto-Updates** in `/xlsettings`. Choose **Always auto-update** for PartyLingo if you want updates from this repository at startup. You do not need to enable automatic updates for every third-party plugin.

## Privacy

- Selected messages, drafts and recent conversation context can be sent to the chosen provider. Linked devices route translations through the paired host, which can read that text and send it to its AI provider. Name masking is partial. Avoid sensitive content.
- Free backup sends the current message or draft without conversation history. It requests zero-price routing and excludes providers that declare data collection. Availability and rate limits vary. The regular OpenRouter mode may use providers that retain text.
- Optional chat history and account credentials are stored locally under the current Windows user. Settings can include personal information. Do not share your configuration folder.

## Manual download

[GitHub repository](https://github.com/abchecker/PartyLingo) · [Latest release](https://github.com/abchecker/PartyLingo/releases/latest)

Manual ZIP installations do not receive repository updates. Dependency notices are included in the archive.
