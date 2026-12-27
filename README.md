# Check your TV’s privacy with one Codex prompt

Find out which services on your Google TV or Android TV can recognize
what’s on screen, collect usage statistics or send diagnostics. Keep your
apps, original Home screen and internet working.

**Copy the [prompt](#copy-this-prompt) once.** Codex walks you through
pairing and makes a private backup. You can stop at the report or approve
specific changes after you see what each one could break.

## Before you start

1. Use a TV you own or manage, its remote, and a computer on the same
   trusted Wi-Fi. Run Codex locally in a new, private folder with terminal
   and local network access. A remote cloud session cannot normally reach
   your TV.
2. On the TV, open **Settings → System → About**. Select **Android TV OS
   build** seven times to unlock Developer options if needed. Menu names
   vary. Some TVs put About under **Device Preferences**.
3. Open **Developer options → Wireless debugging** and turn it on.
   Leave that screen open. Wait to generate the pairing code until Codex
   is ready.

This guide uses Android’s [wireless pairing](https://developer.android.com/tools/adb#connect-to-a-device-over-wi-fi)
for TVs running Android 13 or later. If your TV lacks this feature, read
the [troubleshooting notes](#troubleshooting) before going further.

## Copy this prompt

Use the copy button on the block below. Paste it into Codex as one message.
There are no values to replace.

```text
Help me audit my own Android TV or Google TV for viewing recognition,
usage tracking and diagnostic uploads. Keep my apps and data, stock Home,
Wi-Fi, internet, remote, keyboard, TV inputs and firmware updates working.
Start with a read-only audit. Do not change TV settings or package states
until I approve specific items after seeing your report.

1. Connect only to the TV I identify. Check for Google's Android SDK
Platform-Tools. If missing, get them from Google's official site in a
local work folder. Guide me through Wireless debugging. Have me enter
the temporary code locally at the adb pair prompt. Use the pairing port
for pairing and the main screen's connection port for adb connect.
Check adb devices -l, confirm the model, firmware and active user, and
target every device command with adb -s and the verified endpoint.
Stop if the target is ambiguous or the active user is not owner user 0.
Do not scan the network, enable port 5555 or use root.

2. Use the privacy audit from https://github.com/Gathin23/cleanyourtv
at commit eb7624ec0eaea2a2d255b114655594d25deb7d63. Review the code
before running it. Follow tools/native-adb.md for paired ADB and use
an isolated Python environment. Skip the launcher replacement, example
debloat lists and unrelated instructions. Keep raw device data outside
any repository. Never publish or paste my backup, identifiers, pairing
code, account details, screen contents or viewing history.

3. Before changes, save a local timestamped configuration backup with
the installed, enabled and disabled package lists for user 0, getprop,
and system, secure and global settings. Verify the files and archive.
Record Home, app menu entries, keyboard, TV inputs, update service and
validated internet status. Stop if the backup or baseline is incomplete.

4. Run tools/privacy.py in report mode only, without --write. Check
features, registered components, active services and scheduled jobs
for automatic content recognition (ACR), analytics and telemetry.
Check Google Usage & Diagnostics and optional manufacturer sharing
controls where available. Mark unknowns. Distinguish installed, enabled,
running and proven transmission. Never infer uploads from names,
permissions or network byte counts alone.

5. Show me a short table with the exact package or setting, purpose,
evidence, current state, side effects and undo method. Recommend the
smallest reversible changes. Stop here for my itemized approval.
If I choose report only, skip changes and finish the safety checks.

6. Apply only what I explicitly approve, one change at a time. Prefer
privacy switches. Save the exact original state and a working local
undo command first. For an approved standalone package use reversible
disable-user for user 0. Never uninstall, clear data, replace Home,
change DNS, disable the setup wizard or disable core Android, Google
Play or network services. If Android refuses a component change, stop
that change. Never broaden it to the parent package automatically.

7. On TCL, check whether com.tcl.ttvs bundles analytics with firmware
updates, T-Cast or Alexa. Keep it enabled by default. Only consider
disabling the entire package if I separately accept the specific losses
on my model, no update is running and the other safeguards pass.

8. After each change verify the result, remaining services and jobs,
the original app menu, Home, TV inputs and internet. Check the updater
unless I explicitly waived it. If a protected feature breaks, restore
the last change, verify recovery and stop. If disconnected, give me
the saved recovery steps. Finish with a short report, backup location,
undo instructions, untested items and how to close wireless debugging.
```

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
The prompt pins the reviewed revision and keeps the original launcher.

- [Google Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools)
- [Google’s guide to Usage & Diagnostics](https://support.google.com/android/answer/6078260?hl=en)
- [TCL privacy controls](https://www.tcl.com/global/en/tcl-privacy/privacy-control)
- [Samba TV privacy handbook](https://samba.tv/privacy-center/your-privacy-handbook)
