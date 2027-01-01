# 🌍 PartyLingo – Play Together, Speak Freely

**Version 0.4.0.43** · FFXIV · Windows x64 · Dalamud API 15 · English interface

PartyLingo translates FFXIV chat as you play. Read messages in your preferred language, write replies in your own words and preview the translation before you send it. You can follow raid instructions in party chat, catch up with your Free Company or stay in character during roleplay without switching windows to copy and paste messages.

[Install PartyLingo](#install) · [Link to Host](#link-to-host) · [Privacy](#privacy)

> **Already installed?** Update PartyLingo in `/xlplugins`. Existing links carry over.
>
> **Where are my translations?** PartyLingo opens its own window after setup. Existing users see the tip on login or plugin load unless they already dismissed it. FFXIV chat still shows the original messages. Click **Got it** to dismiss the tip permanently on this profile. **Open DMs** also dismisses it and opens your inbox. If you close the window, type `/partylingo main` to reopen it.

> **Have a 16-digit code?** Type `/partylingo link`, choose **Read in**, paste the code and click **Connect**. New DMs, Party, Say and Free Company messages will be translated automatically. Only link to a host you control. Your host can read the text you send for translation.

## What's new in 0.4.0.43

**Screen effects** make it easier to spot a direct emote or a new target while keeping the center of your screen clear. Dote sends floating hearts up the edges, Blow Kiss adds glossy kisses, and Blush adds peach light and cheek marks. Hug, Wave, Laugh and Target each have their own effect. Other directed emotes still use center alerts.

Open **Settings → Activity → Screen effects**, choose an effect and click **Preview effect**. The preview runs locally without sending a message or adding a log entry.

- **Extra reach** moves the glow and icons inward. Start at 7% on a 43-inch screen or try 10% on a 27-inch screen. The setting uses the game window's width.
- Adjust **Intensity**, **Duration** and **Hearts**. Defaults are 75% intensity, 5 seconds and 12 hearts. Screen effects pause during combat by default.
- To restore center alerts, uncheck **Use screen edges for supported alerts**. Your sound and activity history settings stay the same.

## How translation uses context

AI translation now asks for clearer grammar in both directions while preserving the speaker's tone, uncertainty and intent. When context is enabled, PartyLingo uses anonymous speaker labels to connect a message to earlier remarks by the same person, even when two players share a name on different worlds. Messages marked as undelivered are excluded from translation context.

For example, after someone mentions fishing, "still by the bank" can refer to the riverbank. Context helps with wording, but a translation can still be wrong. This update uses the existing history limits and does not train a personal model. Linked devices use their host's translation instructions. Azure Translator is unchanged.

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

For **Link to Host**, skip to [step 4](#link-to-host). For a personal account, open `/partylingo` → **1 Connection**, turn on **Enable translation** and choose a **Provider**.

| Provider | What you need |
| --- | --- |
| **ChatGPT** | Your own eligible ChatGPT plan |
| **OpenRouter Free** | Your own OpenRouter account for free models, subject to availability and limits |
| **Microsoft Azure** | Your Azure Translator key and region. Charges may apply. |
| **Link to Host** | A one-time code from your own host. No separate ChatGPT sign-in on the linked PC. |

Choose your reading language and channels. Keep **Preview before sending** enabled while getting started. Check the recipient, translation and meaning before you send.

> **When translation is off or paused in Control Panel, pressing Enter sends your original text immediately**, even with translation preview enabled. Channels set to **As typed** also send immediately. If the game rejects your input before sending, the draft stays editable. Standalone punctuation like `>` and `<3` is supported. If the host connection is lost without backup, PartyLingo still asks before sending the original.

<a id="link-to-host"></a>
### 4. Link to Host (optional)

**Already linked?** Your existing settings stay in place after updating. To enable all four channels, type `/partylingo link`, choose your language under **Read in** and click **Enable DM, Party, Say & FC**. You do not need a new code. This keeps your existing reply settings.

**On your host**

1. Make sure your host is online and open its private **Control Panel**.
2. Add a device, give it a name you recognize and generate a **16-digit code**.

**On the PC you want to link**

1. Type `/partylingo link` in the game chat. You can also open `/partylingo` and click **Link to Host** at the top of the left sidebar. The shortcut works even when translation is off.
2. Choose your reading language under **Read in**. Paste the code into **16 digits** and click **Connect**. This enables translation and switches the PC to your host. No invitation file or separate ChatGPT sign-in is needed.
3. Once connected, read new translations in the PartyLingo window that opens automatically.
4. To check your connection later, type `/partylingo link` and look for **Connected to Main**.

**What gets translated?** Quick setup enables automatic translation of new **DMs, Party, Say and Free Company** messages. These channels use your chosen language, replacing their previous language overrides and original-language exceptions. Selected messages, drafts and recent context pass through your host to OpenAI. To change these settings later, open **2 Languages** or **3 Channels**. The **Read** column controls incoming translation.

**Missing the shortcut?** Check that PartyLingo is enabled and updated to 0.4.0.37 or later in `/xlplugins`. On 0.4.0.31, open `/partylingo` → **1 Connection** → **Enable translation**, click the current **Provider** (usually **ChatGPT**) and select **Link to Host**.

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
| `/partylingo link` | Open Link to Host and enter a pairing code |
| `/partylingo main` | Open the main chat window |
| `/partylingo demo` | Test translation without sending anything to players. A connected provider may use a real request. |
| `/partylingo native` | Restore the original game chat |

## 🔄 Automatic updates

Updating keeps your device linked. No new code is needed. Keep the repository enabled and check **Auto-Updates** in `/xlsettings`. Right-click PartyLingo in the plugin list and choose **Always auto-update** if you want updates from this repository at startup. You do not need to enable automatic updates for every third-party plugin.

## Privacy

- Selected messages, drafts and recent conversation context can be sent to the chosen provider. Linked devices route translations through the paired host, which can read that text and send it to its AI provider. Name masking is partial. Avoid sensitive content.
- Free backup sends the current message or draft without conversation history. It requests zero-price routing and excludes providers that declare data collection. Availability and rate limits vary. The regular OpenRouter mode may use providers that retain text.
- Optional chat history and account credentials are stored locally under the current Windows user. Settings can include personal information. Do not share your configuration folder.

## Manual download

[GitHub repository](https://github.com/abchecker/PartyLingo) · [Latest release](https://github.com/abchecker/PartyLingo/releases/latest)

Manual ZIP installations do not receive repository updates. Dependency notices are included in the archive.
