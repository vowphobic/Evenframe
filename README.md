# Evenframe

A Windows optimizer for gaming PCs that measures instead of promising. It applies only settings with a documented effect, saves the old value first, checks that Windows accepted the new one, and can put everything back.

**[Website](https://vowphobic.github.io/Evenframe/)** · **[Download the latest version](https://github.com/vowphobic/Evenframe/releases/latest)**

![The Evenframe dashboard in both themes](docs/dashboard.png)

## Install

1. Download `Evenframe-Setup` from the [latest release](https://github.com/vowphobic/Evenframe/releases/latest) and run it.
2. Windows may show "Windows protected your PC", because the installer has no paid code-signing certificate. Make sure the file came from this page, then choose **More info** and **Run anyway**.

It needs Windows 11, or Windows 10 version 2004 or later, 64-bit, with .NET Framework 4.8. So far it has been tested on one PC (Windows 11, AMD processor, NVIDIA graphics card). Please [report problems](https://github.com/vowphobic/Evenframe/issues).

## Updates

Evenframe looks for a new version shortly after it starts and every 6 hours, but never while a game runs. When there is one, it offers to install it. Choose **Update now** and approve the Windows prompt; the app closes, updates and opens again. Your settings and change history stay.

Every update is signed. The app refuses a file that was altered, is older, or was not released by the developer. You can switch the check off in Settings.

## Daily use

1. Open **Benchmarks** with your game running and press **Measure before**.
2. Open **Optimize**, look through the list and apply what you want. Every change shows its old and new value first.
3. Do the same thing in the game again and press **Measure after**. "Inconclusive" means the difference is no larger than normal variation between runs.
4. If something got worse, undo it on **Restore**.

A **gaming session** (Gaming page) switches the power plan and moves the background apps you chose to efficiency mode while a game runs. It ends when the game closes. If Evenframe is interrupted, the next start puts things back.

**Display** sets the resolution, refresh rate and true stretch (1440 x 1080, 1280 x 960 and others, filling the whole screen without black bars), plus shadows, brightness, contrast, warmth and NVIDIA digital vibrance for each monitor. Each game can have its own resolution and colors, which go back when it closes.

![The Display page](docs/display.png)

- A new resolution goes back by itself after 15 seconds unless you keep it.
- Set the game to the same resolution, full screen. Some games, such as VALORANT, add their own black bars at 4:3 sizes; Evenframe does not work around that.
- Colors stay on while Evenframe runs and do not work with HDR. Vibrance needs an NVIDIA card.

**Controls** has Snap Tap, macros and hotkeys.

![The Controls page](docs/red.png)

- **Snap Tap**: when you hold one direction and press the opposite one, the new one counts at once. Works on any keyboard, with keys you choose.
- **Macros** press keys or clicks while you hold a key, until you press it again, or once. At most 50 presses a second. They never send the Windows, Alt, Esc, Delete or function keys.
- **Hotkeys** for Snap Tap, macros, true stretch, colors and the window. Ctrl+Alt+End stops Snap Tap and all macros.
- Both start switched off and work only while one of your games is in front, unless you choose every program.
- Some games ban or punish macros or Snap Tap. Evenframe switches both off while the ones listed on the page run, such as Counter-Strike 2, VALORANT, Fortnite and Call of Duty. The list cannot cover every game, and each Roblox experience has its own rules, so check first.
- It uses normal Windows functions, no driver, and does not hide itself from anti-cheat software.

**Stability** reads the shutdowns, hardware errors and app crashes Windows recorded in the last 60 days and lists what to check first. While Evenframe runs, it warns when memory, space on the Windows drive or the graphics card's temperature is close to its limit. After a crash it offers to undo changes made in the three days before. It cannot stop a power cut or a failing part.

## If something goes wrong

- Undo one change or all of them on the **Restore** page, or press **Reset to default** to undo everything and clear your settings.
- If the window does not open: press Win+R and run `evenframe --undo-all`.
- If the picture is lost after a resolution or refresh rate change: wait 15 seconds, then try Win+Ctrl+Shift+B, or start Windows in safe mode and undo there.
- If Windows itself misbehaves: run `rstrui` and choose the restore point named Evenframe, if you made one.

The uninstaller offers to put back every Windows setting Evenframe changed.

## What it does not do

It does not overclock, undervolt, empty memory, set process affinity, disable services in bulk, edit boot settings, touch game files or game memory, or turn off Memory Integrity, Defender, the firewall or updates. The Optimize page lists the popular tweaks that were left out, with the reason for each.

CPU temperature is not shown, because reading it needs a kernel driver. Latency figures come from Windows events and leave out the mouse and the monitor, so they are not input-to-photon latency.

## Privacy

There is no account and no telemetry. Without a click, Evenframe contacts only github.com to look for updates and 1.1.1.1 for live ping, and both can be switched off. The network tests contact only the addresses named on their page.

| Place | Contents |
|---|---|
| `%LocalAppData%\Evenframe` | Settings, benchmarks, change history, log |
| `%ProgramData%\Evenframe` | Change history of system-wide settings, writable by administrators only |

Frame capture uses [Intel PresentMon](https://github.com/GameTechDev/PresentMon) 2.6.1 (MIT licence). Evenframe is not affiliated with Intel, NVIDIA, Microsoft or any game.
