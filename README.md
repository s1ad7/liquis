<p align="center">
  <img src="images/icon.png" width="88" alt="Liquis icon">
</p>

<h1 align="center">Liquis</h1>

<p align="center">
  A liquid glass dock for Windows 11.<br>
  It replaces the taskbar, bends whatever sits behind it, and stays out of your games.
</p>

<p align="center">
  <a href="https://github.com/s1ad7/liquis/releases/latest/download/Liquis-win-Setup.exe"><b>Download for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/s1ad7/liquis/releases">Changelog and versions</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/s1ad7/liquis/issues">Report a bug</a>
</p>

https://github.com/user-attachments/assets/8f23a5e8-0a35-4971-8e69-fbd670861427

<br>

## It won't slow your PC down

That's the first thing people ask about a pretty dock, so here are the real numbers.

<p align="center">
  <img src="images/performance.png" alt="0.4% CPU while you work or game, 135 MB of memory at start, 0 frames drawn while hidden, 4 MB app">
</p>

How it stays light:

- **The graphics card draws the glass.** A small shader bends the light on the GPU, so the processor isn't repainting the dock every frame.
- **Hidden means asleep.** When a game or any window covers the dock, it stops drawing completely. It wakes up when you come back to the desktop.
- **It reacts instead of polling.** Liquis waits for Windows to tell it something changed (a window opened, the song changed, Wi-Fi dropped). The few checks it does run are seconds apart, not milliseconds.
- **Animations are capped at about 100 fps**, even on a 200 Hz screen. You can't tell the difference, your CPU can.
- **Memory is honest.** About 135 MB right after start (roughly a third is the graphics driver any GPU-drawn window carries), about 165 MB once you've opened the panels, and it stays there. We tested it: opening panels over and over doesn't make it climb. Apps menu icons are freed a minute after you close it.

Written in Rust, straight on top of Windows (Direct3D, DirectComposition, Direct2D). No browser engine inside, no Electron.

<br>

## Real glass, not a blurred picture

The glass shows what is actually behind it, live: your wallpaper, a window, a video. Panels grow out of the dock like a drop of water and then let go.

<p align="center">
  <img src="images/control_open.gif" width="820" alt="The control centre pulling out of the dock as one piece of liquid glass">
</p>

Pick how it looks in Studio: dark, light or clear glass, how much it bends, how much it blurs.

<p align="center">
  <img src="images/looks.png" alt="The same dock in dark, light and clear glass">
  <br>
  <sub>Dark, light and clear. The blue glow is Studio's caption bubble seen through the glass.</sub>
</p>

<br>

## What's inside

**The dock.** Your pinned and open apps. Icons swell under the cursor and the glass bulges with them.

<p align="center">
  <img src="images/magnify.gif" alt="Moving the mouse across the Liquis dock: icons swell under the cursor and the glass bulges with them">
</p>

<table>
<tr>
<td width="50%" valign="top">

**Control centre**<br>
Wi-Fi, volume, brightness, Bluetooth with headset battery, what's playing, a quick timer, lock, sleep, restart, shut down. SteelSeries Sonar users get their mixer right here.

</td>
<td width="50%" valign="top">

**Apps menu**<br>
Every installed app with search. Type a few letters and press Enter. Pin your favourites to the top.

</td>
</tr>
<tr>
<td valign="top"><img src="images/hero.jpg" alt="Control centre"></td>
<td valign="top"><img src="images/apps_open.gif" alt="Apps menu opening"></td>
</tr>
<tr>
<td valign="top">

**Music and calls**<br>
While a song plays, a pill picks up the album colours and moves with the beat. In a Discord call you get a green pill with the timer: one click to mute your mic or jump back into the call.

</td>
<td valign="top">

**Calendar**<br>
Click the clock. Today, the whole month, and your Windows notifications one click away.

</td>
</tr>
<tr>
<td valign="top"><img src="images/dock.png" alt="Music pill, dock and Discord call pill"></td>
<td valign="top"><img src="images/calendar.jpg" alt="Calendar"></td>
</tr>
</table>

**Music desktop.** Click the album cover in the music pill and a screen of your choice turns into a listening room: the album art fills it, a big clock, what you've been playing, synced lyrics when the song has them, and the player controls. It rises in like a wave.

<p align="center">
  <img src="images/scene.gif" width="420" alt="The music desktop rising over the wallpaper like a wave">
</p>

**Second screen.** Put a small dock there, just a clock (it shows your Discord call too), or nothing. Hover the clock and it fades so you can click what's under it.

<p align="center">
  <img src="images/second.jpg" width="400" alt="Clock pill on the second screen showing a Discord call timer">
</p>

**Studio.** The settings window. Rest the mouse on any option and the dock shows it before you pick it, with a one-line explanation underneath. No guessing what a toggle does.

<table>
<tr>
<td width="50%"><img src="images/studio_home.jpg" alt="Studio home page"></td>
<td width="50%"><img src="images/studio_glass.jpg" alt="Studio glass page with a live preview caption"></td>
</tr>
</table>

Also in there: window previews when you hover an app, hold-and-drag to reorder, the Windows key opens the apps menu, a show-desktop button, the keyboard language, tray apps, and the dock hides itself when something goes fullscreen.

<br>

## Install

1. Download **[Liquis-win-Setup.exe](https://github.com/s1ad7/liquis/releases/latest/download/Liquis-win-Setup.exe)**.
2. Run it. Windows will probably say "Windows protected your PC" because the installer isn't code-signed yet. Click **More info**, then **Run anyway**.
3. Liquis starts and opens Studio so you can set it up in a minute.

**Updates are automatic.** Liquis checks when it starts and every few hours, downloads the small difference, and puts it in place quietly.

**Turn it off, turn it on.** Want your normal taskbar back for a while? Any of these does it:

- right-click the dock and pick **Turn off Liquis**
- Studio › Home › **Turn off**
- press **Ctrl + Alt + L** (works even if the dock is hidden)

To turn it back on, open **Liquis** from the Start menu. Opening it while it's already running brings up Studio instead.

**Uninstall** from Windows Settings › Apps › Installed apps › Liquis. Your normal taskbar comes back.

## Good to know

- Windows 11, 64-bit. Windows 10 is untested.
- Settings live in `%APPDATA%\Liquis`.
- If Liquis ever crashes, a tiny guard (2 MB) brings your taskbar back and restarts the dock.
- **Usage count.** Once a day Liquis downloads a 1-byte file from this repo's releases, so the download counter shows roughly how many people use it. Nothing about you or your PC is sent, and it only talks to GitHub, same as for updates. Switch it off in Studio › Windows › Count me as a user.
- It's a beta. If something looks off, [open an issue](https://github.com/s1ad7/liquis/issues) with a screenshot.

## Credits

Made by [s1ad7](https://github.com/s1ad7).

Liquis is free to download and use. It is not open source: all rights reserved, see [LICENSE](LICENSE.txt). Share the link to this page rather than the installer, so everyone gets updates.
