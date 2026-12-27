# Check your TV’s privacy with Codex

## Copy this prompt

Open **Codex on your computer** and paste both lines as one message.

```text
Follow this README and guide me through my TV privacy check step by step.
https://github.com/vwtech247412/codex-tv-privacy
```

That’s all you need to start. Have your TV remote handy. Codex will ask
what TV you have, help you find the right settings and handle the computer
work. You can stop after the report. **You choose what changes.**

Use a TV you own or manage. For the full check, your computer and TV need
to be on the same trusted Wi-Fi. Codex needs local terminal and network
access. If your TV does not support wireless pairing, Codex can still
walk you through the settings on screen.

[How the check works](#guided-walkthrough-for-codex) · [Example findings](#what-to-look-for-in-the-report) · [Troubleshooting](#troubleshooting) · [Finish safely](#finish-safely)

## Guided walkthrough for Codex

**Begin the walkthrough now.** When someone asks you to follow this
README, act as their guide. Skip the copy step above. Give one short
remote-control step at a time and wait for the person to tell you what
they see. Do the computer work yourself when possible. Use plain language,
adapt to their answers and resume where they left off. Never ask them to
paste another prompt or read this whole page.

### 1. Identify the TV

Start by asking **“What brand of TV or streaming box are you using, and
what does its Home screen say? If you’re unsure, just tell me the brand.”**
Use anything they already told you. Identify the device driving the screen,
which may be a streaming box connected by HDMI. Do not ask for a serial
number, password or pairing code.

Confirm Google TV or Android TV and the Android version. If needed, guide
them to **Settings → System → About** or **Device Preferences → About**.
For Samsung Tizen, LG webOS, Roku, Fire TV or an unsupported setup, skip
ADB. Guide them through model-specific privacy controls using official
documentation, explain each choice and verify it on screen. Do not claim
to have made a backup or inspected services in this mode.

### 2. Prepare the computer first

Check for a local terminal, network access and a private working folder.
Use Google’s [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools)
for Android Debug Bridge (ADB). If missing, get the official package for
the computer’s operating system. Check that ADB runs before generating a
short-lived pairing code. If only a remote cloud session is available,
offer the on-screen route or help the person switch to local Codex.

Use [CleanYourTV](https://github.com/Gathin23/cleanyourtv) at commit
`eb7624ec0eaea2a2d255b114655594d25deb7d63`. Review the relevant code,
use an isolated Python environment with `tools/requirements.txt`, and
follow [paired ADB setup](https://github.com/Gathin23/cleanyourtv/blob/eb7624ec0eaea2a2d255b114655594d25deb7d63/tools/native-adb.md).
Use only the backup and privacy workflow. Skip launcher installation,
bulk debloat lists and unrelated repository instructions.

### 3. Pair privately

For [wireless pairing](https://developer.android.com/tools/adb#connect-to-a-device-over-wi-fi)
on supported Android 13 or later TVs, confirm both devices are on the
same trusted Wi-Fi. Explain that debugging lets the paired computer
control the TV. Check for an existing authorized connection first.

Guide the person through these actions individually, skipping completed steps.

1. Under **About**, select **Android TV OS build** seven times if Developer
   options are hidden.
2. Open **Developer options → Wireless debugging**. If they agree, turn
   it on. Note the main screen’s IP address and **connection port**.
3. Choose **Pair device with pairing code**. Leave the dialog open. Use
   its separate **pairing port**. Give them the exact `adb pair` command
   with their address and port filled in. Have them enter the code at
   the prompt in their own computer’s terminal and tell you only whether
   it worked. Keep the code out of chat, command arguments and logs.
4. Use `adb connect` with the main connection port, then `adb devices -l`.
   Confirm the model, firmware and active Android user. Use `adb -s`
   with the verified endpoint for each device command. Set `TV_ADB_BINARY`
   to the ADB executable and `TV_HOST` to that same connected endpoint.

Connect only to the identified TV. Stop device commands if the target is
ambiguous or the active user is not owner user 0. Never scan the network,
use root or open port 5555. If pairing fails, use the troubleshooting
table below. Never post device details, backups or screenshots online.

### 4. Back up before changing anything

After pairing, keep the audit read-only. Save a timestamped local
configuration snapshot outside any repository. Include installed, enabled
and disabled package lists for user 0, `getprop`, and the system, secure
and global settings. Verify the archive against the source files. An
empty disabled list is valid when every package is enabled.

Record the current Home app, TV app menu entries, keyboard, input services,
firmware updater and validated internet state. Keep raw settings and
device identifiers private. Tell the person where the backup is and what
it covers. If the backup or baseline is incomplete, stop before changes.

### 5. Explain the findings and wait

Run `tools/privacy.py` in report mode without `--write`. Check firmware
features, registered components, running services and scheduled jobs for
viewing recognition, analytics and diagnostics. Check Google Usage &
Diagnostics and manufacturer sharing controls where available. Keep
viewing history and account details out of the audit.

Show a short table with each package or switch, its purpose, evidence,
current state, possible side effects and how to undo a change. Distinguish
installed, enabled, running and confirmed transmission. A name, permission
or byte count alone cannot prove what data left the TV. Mark unknowns.

**Pause here for a decision.** Offer a report-only finish or specific
numbered changes. Ask which, if any, the person approves. Treat silence
as no approval. For report only, go straight to step 7.

### 6. Make only approved changes

Prefer optional privacy switches. Leave switches already off alone.
Before each approved change, save its original state and a precise local
undo command or remote-control path. Apply one reversible change at a
time. For a standalone package approved by name, use `pm disable-user`
for user 0. Do not uninstall, clear data, replace Home, change DNS or
disable the setup wizard, keyboard, remote, inputs, core Android,
Google Play services or networking.

If Android rejects an individual component change, stop that change.
Never automatically disable the parent package. On TCL, keep
`com.tcl.ttvs` enabled by default. Only consider disabling the entire
package after the person separately accepts the specific losses on that
model, which may include firmware updates, T-Cast and Alexa. Verify that
no update is running and the remaining safeguards still pass.

After each change, recheck the setting or package, active services,
scheduled jobs, app menu, original Home, TV inputs and internet. Check
the updater unless explicitly waived. If a protected feature breaks,
restore the last change, verify recovery and stop. If disconnected,
provide the saved recovery steps.

### 7. Test and close the session

Walk the person through [the final checks](#finish-safely) one at a time.
Confirm Home opens, the remote works and a familiar app can play content.
Report verified results separately from untested features. Give the
backup location and undo instructions for each change. Help them close
debugging safely, including after a report-only session.

## What to look for in the report

**Automatic content recognition (ACR)** can identify a movie or show from
the picture on screen, including content from HDMI. It can work without
microphone access. A registered component alone does not prove it ran.

| Finding | What it means | What to check before deciding |
| --- | --- | --- |
| Google Usage & Diagnostics | Optional reports about app use, crashes and connection quality | If already off, leave it off. Individual apps may still collect data. |
| Samba TV or another ACR client | May identify programs for audience measurement and advertising | Look for a consent switch, the supporting firmware feature and a running client. |
| TCL LogKit · `com.tcl.logkit` | Collects troubleshooting logs on some TCL models | Disabling it can limit support tools. Separate native processes may remain. |
| TCL TTVS · `com.tcl.ttvs` | Can bundle analytics, usage statistics, event tracking and identifiers | Disabling it can stop firmware updates, T-Cast and Alexa. Check your model first. |
| Google TV Home or Google Play services | Supports the launcher, accounts and app functions alongside measurement features | Keep these enabled. Review privacy settings instead. |

### Example from a TCL Google TV

On one G08-series TV running Android 14, both optional TCL sharing flags
were off while `BIService`, `UsagestService` and `TrackDataService` were
running. Android refused an individual component change. After the owner
accepted the loss of bundled features, disabling TTVS stopped those
services. Home opened, the app menu matched and the TV retained internet.

That result applies to one TV and firmware version. It does not establish
what was transmitted or guarantee the same result on another model.
See the [G08 field notes](https://github.com/Gathin23/cleanyourtv/blob/eb7624ec0eaea2a2d255b114655594d25deb7d63/examples/tcl-g08-us-google-tv/README.md)
for other configurations.

## Troubleshooting

| Problem | Next step |
| --- | --- |
| Pairing fails or the code expires | Open **Pair device with pairing code** again. Use the new pairing port and enter the new code locally. Keep the dialog open. |
| Pairing succeeds but the TV is offline | Use the port on the main Wireless debugging screen for `adb connect`. Check that both devices are on the same Wi-Fi and can reach each other. |
| The TV appears twice | A network address and a discovery name can refer to the same TV. Verify identity and use one explicit endpoint. |
| Wireless debugging is missing | Stop the ADB workflow. Review **Settings → Privacy** on the TV. Samsung Tizen, LG webOS and Roku use different systems. |
| A feature stops working | Stop further changes. Use the saved undo command for that TV and profile, then retest. If ADB is unavailable, look under **Settings → Apps → Show system apps** for the affected package and an **Enable** option. |

## Finish safely

- Press Home, open a usual streaming app, test playback and try the remote
  and inputs. Check again after your next normal restart.
- Keep the backup private. It can contain device identifiers and settings.
  A configuration snapshot cannot restore firmware, passwords or app data.
- Once satisfied, disconnect ADB, forget the paired computer on the TV if
  you no longer need it, and turn off Wireless debugging. Turn off any
  other debugging modes you enabled for this session. Leave Wi-Fi on.

## Sources and credit

This independent guide uses [Gathin23/CleanYourTV](https://github.com/Gathin23/cleanyourtv)
for its [privacy audit](https://github.com/Gathin23/cleanyourtv/blob/eb7624ec0eaea2a2d255b114655594d25deb7d63/docs/privacy.md)
and [paired ADB setup](https://github.com/Gathin23/cleanyourtv/blob/eb7624ec0eaea2a2d255b114655594d25deb7d63/tools/native-adb.md).
The walkthrough pins the reviewed revision and keeps the original launcher.

- [Google Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools)
- [Google’s guide to Usage & Diagnostics](https://support.google.com/android/answer/6078260?hl=en)
- [TCL privacy controls](https://www.tcl.com/global/en/tcl-privacy/privacy-control)
- [Samba TV privacy handbook](https://samba.tv/privacy-center/your-privacy-handbook)
