<p align="center"><img src="images/banner.svg" alt="PCTuner" width="260"></p>

<p align="center">A free Windows app that finds the performance settings your gaming PC is missing and helps you turn them on.</p>

<p align="center"><a href="https://github.com/Pete-orange/PCTuner-releases/releases/latest"><img src="images/download.svg" alt="Download PCTuner for Windows" width="300"></a></p>

<p align="center">For Windows 10 and 11. There's nothing to install.</p>

<p align="center">
<a href="#get-started">Get started</a> ·
<a href="#fix-one-thing-at-a-time">Fix things</a> ·
<a href="#see-if-it-helped">Speed test</a> ·
<a href="#watch-your-games-live">Live monitor overlay</a> ·
<a href="#get-settings-for-each-game">Game settings</a> ·
<a href="#questions">Questions</a> ·
<a href="#whats-changed">What's changed</a>
</p>

---

Many gaming PCs are slower than they need to be because a setting was never turned on. PCTuner checks yours, explains what it finds in plain language, and starts with what helps most.

<p align="center"><img src="images/report.png" alt="The PCTuner dashboard with 10 things to improve, starting with a monitor plugged into the wrong port" width="760"></p>

<p align="center"><sub>Pictures on this page show example PCs and made-up results.</sub></p>

## Get started

1. **[Download PCTuner.exe](https://github.com/Pete-orange/PCTuner-releases/releases/latest)** and open it.
2. Windows may show a warning, because PCTuner isn't signed yet. If you downloaded it from this page, choose **More info**, then **Run anyway**.
3. Read the first page and press **Okay**, then press **Scan my PC**.

The scan only looks. It doesn't change anything on your PC.

## Fix one thing at a time

After the scan, PCTuner takes you through what it found, starting with the biggest likely gain.

<p align="center"><img src="images/steps.png" alt="The step by step page with three steps: Test, Fix and Test again" width="760"></p>

1. **Test.** See how fast your PC is now, so you can compare later.
2. **Fix.** The ring turns green piece by piece as PCTuner confirms your fixes. Each item shows its likely impact, risk and effort. Some Windows settings have a one-click fix, and the rest come with instructions.
3. **Test again.** See if it made a difference.

Then PCTuner takes one last look at your PC and shows how it went: what you fixed, what your PC looked like before, and whether it got faster. From there, go on to the **Live monitor overlay** or **See my dashboard**, or close PCTuner.

<p align="center"><img src="images/finish.png" alt="The finish page: 2 things fixed, a ring that went from 2 to 4 out of 13, and a test that got 20% faster" width="760"></p>

Not sure about something? Press **Skip for now**. It stays on your **Dashboard**, the page with all your results, fixes, tests and tips. To go there right away, press **Go to the dashboard**.

- **Your system**, near the top of the dashboard, lists your processor, graphics card, memory, monitor, graphics driver and Windows version.
- **Changed your mind?** One-click fixes are listed under "Changes you can undo" on the dashboard. Press **Undo** to go back.
- **BIOS settings** come with a guide. The BIOS is the menu your PC has before Windows starts. PCTuner never changes it for you, and it tells you what to check first.
- **Don't know a word?** Point at any word with a dotted line to see what it means.

## See if it helped

Press **PC speed test** to run a short 3D test before and after a change. You don't need a game for it. It fills your screen for about a minute, so close other programs first.

Not every fix makes this number go up. A higher refresh rate and G-Sync make motion smoother without raising FPS, and some fixes only help in certain games. When you've fixed something the test can't show, PCTuner says so next to your result.

<p align="center"><img src="images/speed-test.png" alt="Speed test results with a dial and a graph for each part, before and after a change" width="760"></p>

You can also test a real game: press **Test a game instead** further down the same page. Each test joins that game's FPS history, where you can note what you changed.

<p align="center"><img src="images/fps-history.png" alt="A graph with a dot for each test of a game, rising from 71 to 114 FPS" width="760"></p>

## Watch your games live

The overlay shows how a game is running while you play.

1. Start your game in **borderless** or **windowed** mode. The overlay can't appear over games in exclusive full screen.
2. Switch to PCTuner, press **Live monitor overlay** and choose your game.
3. Press **Show overlay in game** and allow it when Windows asks. Windows only lets an app measure a game with your permission.
4. Go back to your game. When you close it, the overlay turns off by itself.

| Keys | What they do |
|---|---|
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>F9</kbd> | Go to the next view: only FPS, readings, expanded details, readings with recommended settings, hidden |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>F10</kbd> | Compare a game setting. Press it before you change the setting, then again after |

<table align="center"><tr>
<td align="center" valign="top" rowspan="2"><img src="images/overlay-details.png" alt="The overlay with expanded details in two columns, and one moving graph with a coloured line for each part" width="400"><br><sub>Expanded details. The graph moves as you play.</sub></td>
<td align="center" valign="top"><img src="images/overlay-readings.png" alt="The small overlay with the main readings" width="220"><br><sub>Readings</sub></td>
</tr><tr>
<td align="center" valign="top"><img src="images/overlay-settings.png" alt="The readings, and next to them recommended settings such as Shadows from Ultra to Medium" width="440"><br><sub>Readings with recommended settings</sub></td>
</tr></table>

In a game, the box is see-through. Open **Change how it looks** on the overlay page to choose how much, which view it starts with, what the expanded details show, and whether they show next to the recommended settings.

## Get settings for each game

On the **Live monitor overlay** page, open **Recommended settings** and choose a game. Say whether you want it smoother or better looking, and what FPS you're aiming for.

You can also choose whether to include DLSS, which is called FSR or XeSS on some cards:

- Benefits: DLSS can raise FPS a lot, often with little visible difference on its Quality setting. Its frame generation makes motion look smoother, and works best when the game already runs at 60 FPS or more.
- Drawbacks: the picture may not look as sharp, and it can cause input lag, mostly with frame generation.

<p align="center"><img src="images/game-settings.png" alt="Recommended settings for a game, with what each one is now and what to change it to" width="640"></p>

The meter shows how close the game is to your goal. PCTuner only uses speeds it has measured, so play with the overlay on or test the game first.

Further down, **Test one setting at a time** shows what each setting did in that game. To test one:

1. Click its tile, and turn the overlay on.
2. In the game, stand still somewhere busy and press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>F10</kbd>. Wait for two beeps.
3. Change only that setting in the game, go back to the same spot and press the keys again.

<p align="center"><img src="images/test-board.png" alt="The test board with a tile for each setting, such as Shadows: 23% faster" width="640"></p>

- PCTuner finds your games from Steam, Epic Games and GOG.
- For many Unreal Engine games and Path of Exile 2, it also shows what each setting is now. Other games get general advice for now.
- The advice gets better after you've played with the overlay on, and after you've compared settings yourself.
- PCTuner never changes a game's settings. You make the changes in the game.

## Make it yours

Press **Settings** on the dashboard to choose one of ten colour themes, change any of the keys, move the overlay to another corner, or make it more see-through. The background can be **Dark**, **Light** or **Follow theme**, which gives each theme a dark colour that goes with it. The overlay in your games always stays dark.

To change a key, hold the new one, or up to three together such as <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>G</kbd>, and let go. A single key works for the overlay too, but an F key or <kbd>Ctrl</kbd> + <kbd>Shift</kbd> with another key is safer. Your game may not get a key that the overlay uses, so a key you play or type with would stop working there.

<p align="center"><img src="images/themes.png" alt="The ten colour themes: Ice, Volt, Cobalt, Redline, Ember, Gold, Ultraviolet, Hot pink, Mint and Synth" width="260"></p>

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

Your results, your choices and the list of changes it can undo are in one folder on your PC. In PCTuner, press **Settings**, then **Open the folder** under "Your files". To get there yourself:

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

- This is an early version. It has mostly been tested on one Windows 10 PC.
- Changing settings carries some risk, and you're responsible for the changes you make. The app shows the full disclaimer when you first open it.
- Only download PCTuner from this page.

---

## What's changed

### 0.26.0

- **Know what the speed test can't show.** Some fixes, such as a higher refresh rate, don't change FPS. The result now names them and says why, so they don't look like they failed.
- **A heavier speed test for the fastest graphics cards.** PCTuner moves up to it by itself when a card has enough room. Your saved results still count.

<details><summary><b>Earlier versions</b></summary>

**0.25.1**

- Test again after restarting a game. Some settings need the game to restart. PCTuner now finds the game again by itself, and says so if it isn't running.
- Fairer advice from your own tests. A comparison that was interrupted no longer affects the next one.
- Only one PCTuner at a time. Opening it twice brings the open one to the front, so your saved results can't be overwritten.
- No guessing about SSDs. If Windows doesn't say what kind of drive you have, PCTuner tells you that.
- A faster game list. The page for testing a game opens sooner.

**0.25.0**

- A proper finish for step by step. After the last test you see what you fixed and what difference it made, instead of leaving the steps right away.
- Clearer names. The report page is now the Dashboard, and the game overlay is now the Live monitor overlay.
- A simpler overlay page. Pick your game, press one button, and open the rest only when you need it.
- Clearer pages for beginners. Recommended settings come first on their page, warnings are above the buttons, and the BIOS guide says how to leave without saving.
- Better advice about FPS limits. The overlay now spots an FPS limit at any number, and no longer blames your processor for it.
- No more blank game list. Recommended settings always shows which game the advice is for.
- Your result first. After a game test, the page goes straight to the result.
- One setting for animations. Buttons now move slightly when pressed. You can turn that off in Settings, along with the moving dials and graphs and the animated scan.

**0.24.0**

- More colour from your theme. Titles, icons, button edges, boxes and arrows follow it too.
- Choose your background. Dark, light, or a colour that goes with your theme.

**0.23.1**
- A simpler start. The disclaimer has one Okay button, and PCTuner waits until you press Scan my PC.
- Updated disclaimer.

**0.23.0**
- See how close you are to your goal. A meter compares your game's speed with the frame rate you're aiming for.
- A test board for each game. It shows which settings you've tested, what each one did, and which to try next.
- FPS history. Every full test of a game is a dot on a graph, with your own note.
- BIOS guides without tick boxes. The warnings now show above the steps.
- A clearer report. The first thing to fix stands out, the rest are short rows, and one button shows what to do next.
- Watch the ring turn green. Step by step fills in a piece each time PCTuner confirms a fix.
- Test results in large letters. They start with the clearest change.
- See what's in your PC. Your processor, graphics card, memory, monitor, driver and Windows version are on the start screen and in the report.
- Shorter expanded details in the overlay. They no longer list what's in your PC.

**0.20.0**
- Choose any key for the overlay, or up to three together.
- The colour themes are in a drop-down list.
- The overlay's keys only work in your game.

**0.19.0**
- You can choose what the expanded details show.

**0.18.0**
- Bigger text in the overlay, with numbers close to their names.
- A view with only FPS.
- You can leave DLSS out of the recommended settings.

**0.17.0**
- The overlay's box is more see-through, and you can choose how much.
- Recommended settings show next to your readings.
- Every theme has the same dark grey background.

**0.16.4**
- Updated disclaimer.

**0.16.3**
- The overlay turns off by itself when you close your game.

**0.16.2**
- Skipped items come back when you scan again.
- Step by step ends at your report.

**0.16.1**
- One graph with everything in the overlay's view with expanded details.
- The Settings page shows where PCTuner keeps your files.

**0.16.0**
- Ten colour themes, and a new look with a black background.
- PCTuner finds your games. For many of them it also shows the settings you use now.
- Moving graphs in the overlay, and the slowest 0.1% of frames.
- Step by step after a scan.
- Advice that learns from your own tests.
- You can change the keys.

**0.15.1**
- Short names such as FPS now show what the letters stand for.
- The overlay page explains why Windows asks for permission.

**0.15.0**
- Four overlay views, including expanded details and recommended settings.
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
