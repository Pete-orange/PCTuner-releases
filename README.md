<p align="center"><img src="images/banner.svg" alt="PCTuner. Find the speed your gaming PC is missing." width="100%"></p>

<p align="center"><a href="https://github.com/Pete-orange/PCTuner-releases/releases/latest"><img src="images/download.svg" alt="Download PCTuner for Windows" width="300"></a></p>

<p align="center">Free to download, for Windows 10 and 11. There's nothing to install.</p>

<p align="center">
<a href="#get-started">Get started</a> ·
<a href="#fix-one-thing-at-a-time">Fix things</a> ·
<a href="#see-if-it-helped">Speed test</a> ·
<a href="#watch-your-games-live">Game overlay</a> ·
<a href="#get-settings-for-each-game">Game settings</a> ·
<a href="#questions">Questions</a> ·
<a href="#whats-changed">What's changed</a>
</p>

---

Many gaming PCs are slower than they need to be because a setting was never turned on. PCTuner finds those settings, explains them in plain language and helps you turn them on.

<p align="center"><img src="images/report.png" alt="A PCTuner report with 10 things to improve, starting with a monitor plugged into the wrong port" width="760"></p>

<p align="center"><sub>Pictures on this page show example PCs and made-up results.</sub></p>

## Get started

1. **[Download PCTuner.exe](https://github.com/Pete-orange/PCTuner-releases/releases/latest)** and open it.
2. Windows may show a warning, because PCTuner isn't signed yet. If you downloaded it from this page, choose **More info**, then **Run anyway**.
3. Read the disclaimer, then press **Accept and scan my PC**.

The scan only looks. It doesn't change anything on your PC.

## Fix one thing at a time

After the scan, PCTuner takes you through what it found, starting with the biggest likely gain.

<p align="center"><img src="images/steps.png" alt="The step by step page with four steps: Test, Fix, Test again and Play" width="760"></p>

1. **Test.** See how fast your PC is now, so you can compare later.
2. **Fix.** Each item shows its likely impact, risk and effort. Some Windows settings have a one-click fix, and the rest come with instructions.
3. **Test again.** See if it made a difference.
4. **Play.** Turn on the overlay and tune each game.

Not sure about something? Press **Skip for now**. To see everything at once, press **Go to the report**.

- **Changed your mind?** One-click fixes are listed under "Changes you've made" in the report. Press **Undo** to go back.
- **BIOS settings** come with a guide. The BIOS is the menu your PC has before Windows starts. PCTuner never changes it for you, and it tells you what to check first.
- **Don't know a word?** Point at any word with a dotted line to see what it means.

## See if it helped

Press **Speed test** to run a short 3D test before and after a change. You don't need a game for it. It fills your screen for about a minute, so close other programs first.

<p align="center"><img src="images/speed-test.png" alt="Speed test results with a dial and a graph for each part, before and after a change" width="760"></p>

You can also test a real game: press **Test a game instead** further down the same page.

## Watch your games live

The overlay shows how a game is running while you play.

1. Start your game in **borderless** or **windowed** mode. The overlay can't appear over games in exclusive full screen.
2. Switch to PCTuner, press **Game overlay** and choose your game.
3. Press **Show overlay in game** and allow it when Windows asks. Windows only lets an app measure a game with your permission.
4. Go back to your game.

| Keys | What they do |
|---|---|
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>F9</kbd> | Go to the next view: readings, all details, recommended settings, hidden |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>F10</kbd> | Compare a game setting. Press it before you change the setting, then again after |

<p align="center"><img src="images/overlay-details.png" alt="The overlay with all details and moving graphs" width="742"></p>

<p align="center"><sub>The view with all details. The graphs move as you play.</sub></p>

<table align="center"><tr>
<td align="center" valign="top"><img src="images/overlay-readings.png" alt="The small overlay with the main readings" width="228"><br><sub>Readings</sub></td>
<td align="center" valign="top"><img src="images/overlay-settings.png" alt="The overlay with recommended settings, such as Shadows from Ultra to Medium" width="318"><br><sub>Recommended settings</sub></td>
</tr></table>

## Get settings for each game

On the **Game overlay** page, open **Recommended settings** and choose a game. Say whether you want it smoother or better looking, and what frame rate you're aiming for.

<p align="center"><img src="images/game-settings.png" alt="Recommended settings for a game, with what each one is now and what to change it to" width="640"></p>

- PCTuner finds your games from Steam, Epic Games and GOG.
- For many Unreal Engine games and Path of Exile 2, it also shows what each setting is now. Other games get general advice for now.
- The advice gets better after you've played with the overlay on, and after you've compared settings yourself.
- PCTuner never changes a game's settings. You make the changes in the game.

## Make it yours

Press **Settings** in the report to choose one of ten colour themes, change any of the keys, or move the overlay to another corner.

<p align="center"><img src="images/themes.png" alt="The ten colour themes: Ice, Volt, Cobalt, Redline, Ember, Gold, Ultraviolet, Hot pink, Mint and Synth" width="760"></p>

## Questions

<details><summary><b>Will it change anything without asking?</b></summary><br>

No. Scanning is read-only, and nothing changes unless you choose a fix.

</details>
<details><summary><b>Will my PC be faster?</b></summary><br>

It depends on what's missing. PCTuner doesn't guarantee better performance, which is why it has tests to check for yourself. If your PC is already set up well, it says so.

</details>
<details><summary><b>Is the overlay safe in online games?</b></summary><br>

It's an ordinary window on top of the game, and PCTuner puts nothing inside the game itself. We still can't promise how every anti-cheat system will treat an overlay. If you're unsure, leave it off in online games. It's also on by default during game tests, and you can turn it off there.

</details>
<details><summary><b>Does it send my information anywhere?</b></summary><br>

No. When it opens, PCTuner asks GitHub whether there's a newer version, and sends no information about your PC. Your results stay on your computer.

</details>
<details><summary><b>How do I update it?</b></summary><br>

The update button in PCTuner turns green when there's a new version. It opens the download page. Replace the old file with the new one, and your saved results are kept.

</details>
<details><summary><b>Where does it keep my files?</b></summary><br>

Your results, your choices and the list of changes it can undo are in one folder on your PC. To get there:

1. Press <kbd>Windows</kbd> + <kbd>R</kbd>.
2. Type or paste `%LOCALAPPDATA%\PCTuner`
3. Press <kbd>Enter</kbd>.

</details>
<details><summary><b>How do I remove it?</b></summary><br>

1. In PCTuner, undo any fixes you don't want to keep. It can't undo them once its files are gone.
2. Close PCTuner and delete PCTuner.exe.
3. To remove your saved results too, press <kbd>Windows</kbd> + <kbd>R</kbd>, type `%LOCALAPPDATA%` and press <kbd>Enter</kbd>. Then delete the folder named PCTuner.

</details>

## Good to know

- This is an early version. It has mostly been tested on one Windows 10 PC, and the overlay hasn't been tested in real games yet.
- Changing settings carries some risk, and you're responsible for the changes you make. The app shows the full disclaimer before the first scan.
- Only download PCTuner from this page.

---

## What's changed

### 0.16.0

- **Ten colour themes.** PCTuner has a new look, with a black background and bright dials, graphs and buttons. Pick another theme at the top of the new Settings page. It changes the game overlay too.
- **Advice for the games you have.** PCTuner finds your games from Steam, Epic Games and GOG. For many Unreal Engine games and Path of Exile 2, it can also read the settings you use now and say what to change, such as "Ultra → High". It only reads these files and never changes them. Other games get general advice for now.
- **Moving graphs in the overlay.** The view with all details now shows FPS, frame time, graphics card, card memory and processor as they change.
- **Step by step after a scan.** PCTuner takes you through one thing at a time: test, fix, test again and play. You can skip it and go straight to the report.
- **Learns from your own tests.** Compare a game setting before and after, and the advice for that game uses what you found.
- **Your own keys.** Change any key PCTuner uses on the Settings page, in case a game already uses it.
- **Slowest 0.1% of frames**, next to the slowest 1%, to show rare stutters.
- "Not for me" is now "Skip for now".

<details><summary><b>Earlier versions</b></summary>

**0.15.1**
- Short names such as FPS now show what the letters stand for.
- The overlay page explains why Windows asks for permission.

**0.15.0**
- Four overlay views, including all details and recommended settings.
- A frame rate goal for each PC.
- The overlay stays on during game tests.

**0.14.0**
- Recommended game settings.
- PCTuner opens with your last results.
- Links to official help and real BIOS pictures.

**0.13.0 and 0.13.1**
- You start the scan yourself, with animated results.
- The first version of the game overlay.

</details>

[See every version](https://github.com/Pete-orange/PCTuner-releases/releases)
