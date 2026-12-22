<p align="center">
  <a href="https://moamendaif.github.io/apps/asl-al-tilawa/#showcase"><img src="media/00-brand.gif" width="100%" alt="Asl Al-Tilawa • أصل التلاوة"></a>
</p>

<h1 align="center">Asl Al-Tilawa &nbsp;·&nbsp; أصل التلاوة</h1>

<p align="center">
  <b>Listen live from Cairo, Makkah and Madinah, tune in to one reciter or choose a surah to keep offline.</b><br>
  <sub>Free for Mac and Windows &nbsp; · &nbsp; Arabic and English &nbsp; · &nbsp; No account required</sub>
</p>

<p align="center">
  <a href="https://github.com/moamendaif/Asl-Al-Tilawa/releases/download/v1.26/asl-altilawa-mac-1.26.dmg"><b>↓ Download for Mac</b></a> &nbsp; · &nbsp;
  <a href="https://github.com/moamendaif/Asl-Al-Tilawa/releases/download/v1.26/asl-altilawa-setup-1.25.1-x64.exe"><b>↓ Windows x64</b></a> &nbsp; · &nbsp;
  <a href="https://github.com/moamendaif/Asl-Al-Tilawa/releases/download/v1.26/asl-altilawa-setup-1.25.1-arm64.exe"><b>↓ Windows ARM64</b></a>
</p>
<p align="center">
  <a href="#install">Install</a> &nbsp; · &nbsp;
  <a href="#how-to-use">How to use</a> &nbsp; · &nbsp;
  <a href="#controls-and-shortcuts">Shortcuts</a> &nbsp; · &nbsp;
  <a href="#faq">FAQ</a> &nbsp; · &nbsp;
  <a href="https://moamendaif.github.io/apps/asl-al-tilawa/">Website</a>
</p>

<p align="center">
  <img src="media/01-cairo.jpg" width="100%" alt="Cairo Quran Radio with a sample program schedule in Cairo time."><br>
  <img src="media/02-radio.gif" width="100%" alt="Tune in to Al-Minshawi and choose a new starting point."><br>
  <img src="media/03-player.jpg" width="100%" alt="Listen to Al-Fatihah by Al-Husary at normal speed, 1.25× or 1.5×."><br>
  <img src="media/04-library.gif" width="100%" alt="Save Al-Fatihah and find it in your library for offline listening."><br>
  <img src="media/05-platforms.jpg" width="100%" alt="Available now on Mac and Windows.">
</p>

## Install

**Version 1.26 for Mac and 1.25.1 for Windows**: **Makkah Radio** now plays the Saudi Quran TV channel itself, the same as on television (audio only, light on data). Version 1.25 added **Makkah Radio** and **Madinah Radio** and a new Radio page. If you have 1.23 or later, the update arrives automatically. The installer contains the player. You choose which recordings to save on your computer.

| Your computer | Installer | Size |
|:---|:---|---:|
| Mac with Apple silicon or Intel, macOS 15 or later | [**Download for Mac**](https://github.com/moamendaif/Asl-Al-Tilawa/releases/download/v1.26/asl-altilawa-mac-1.26.dmg) | 4.7 MB |
| Windows on Intel or AMD, 64-bit | [**Download for Windows x64**](https://github.com/moamendaif/Asl-Al-Tilawa/releases/download/v1.26/asl-altilawa-setup-1.25.1-x64.exe) | 125 MB |
| Windows on Arm, 64-bit | [**Download for Windows ARM64**](https://github.com/moamendaif/Asl-Al-Tilawa/releases/download/v1.26/asl-altilawa-setup-1.25.1-arm64.exe) | 119 MB |

### Mac

1. Download **[asl-altilawa-mac-1.26.dmg](https://github.com/moamendaif/Asl-Al-Tilawa/releases/download/v1.26/asl-altilawa-mac-1.26.dmg)** and open it.
2. Drag **أصل التلاوة** onto the **Applications** folder, then eject the disk image.
3. Open **Applications** and double-click **أصل التلاوة**.

#### The first time you open it: “Apple could not verify…”

أصل التلاوة is free and doesn’t come from the App Store, so it isn’t notarized by Apple. The first time you open it, macOS shows a message such as **“أصل التلاوة” Not Opened** or **“أصل التلاوة” can’t be opened because Apple cannot check it for malicious software**. This is expected. You allow the app once, and macOS remembers your choice.

1. In that message, click **Done** (or **OK**). Don’t click **Move to Trash**.
2. Open the **Apple menu → System Settings → Privacy & Security**.
3. Scroll down to **Security**. You’ll see **“أصل التلاوة” was blocked to protect your Mac** (or *was blocked from use because it is not from an identified developer*). Click **Open Anyway**.
   The button only appears for about an hour after you try to open the app. If you don’t see it, double-click the app in Applications again, then come back here.
4. Enter your Mac password or use Touch ID when asked.
5. One more message appears. Click **Open Anyway** (or **Open**). The app starts, and from now on it opens normally with a double-click.

<details>
<summary><b>What if macOS says the app “is damaged and can’t be opened”?</b></summary>

When you download from this page, this message usually comes from the download tag that macOS adds to the app, not from a broken file. To clear the tag:

1. Make sure **أصل التلاوة** is already in **Applications**.
2. Open **Terminal**: press <kbd>⌘</kbd> + <kbd>Space</kbd>, type **Terminal** and press **Return**.
3. Type `xattr -cr ` (with a space at the end), drag **أصل التلاوة** from Applications into the Terminal window, and press **Return**. The line looks like this:
   ```sh
   xattr -cr "/Applications/أصل التلاوة.app"
   ```
4. Close Terminal and open the app again. If the “Apple could not verify” message appears, follow the steps above.

If macOS says the app **contains malware**, don’t open it. Move it to the Trash and report the problem.

You can also [verify your download](#verify-your-download) before opening it. · [Apple’s guide to opening apps safely](https://support.apple.com/en-us/102445)
</details>

### Windows

1. Check which installer you need: open **Settings → System → About** and look at **System type**. *x64-based processor* → **Windows x64**. *ARM-based processor* → **Windows ARM64**.
2. Download the matching installer from the [table above](#install).
3. **If your browser warns about the download.** The installer is new and isn’t signed with a paid certificate, so the browser may hold it back:
   - **Microsoft Edge** says it *isn’t commonly downloaded*. Point to the download, click **…** (More actions) and choose **Keep**. If you see **Show more**, click it, then **Keep anyway**.
   - **Google Chrome** says it’s *suspicious* or *may be dangerous*. In the downloads list, click **Keep** or **Download suspicious file**.
4. Open the downloaded **.exe** file.
5. **If Windows shows “Windows protected your PC”.** This blue window from Microsoft Defender SmartScreen appears for new apps and has only a **Don’t run** button at first. Click **More info**, check that the app name matches, then click **Run anyway**.
6. **If Windows asks “Do you want to allow this app to make changes to your device?”**, click **Yes**.
7. Follow the setup prompts. The installer chooses the destination folder for you.
8. Open **أصل التلاوة** from the Start menu or the desktop shortcut.

<details>
<summary><b>What if Windows says “Smart App Control blocked an app” or “Part of this app has been blocked”?</b></summary>

Smart App Control is a Windows 11 security feature that blocks every app without a paid signature, and it has no **Run anyway** button. The only way to install is to turn it off: open **Start → Windows Security → App & browser control → Smart App Control settings** and choose **Off**, then run the installer again. On some Windows versions you can’t turn Smart App Control back on without resetting Windows, so decide whether that suits you first.
</details>

If Windows Security or your antivirus reports a **threat**, or your organization blocks installation, stop and [check the file](#verify-your-download) or contact support.

> **Switch to English** · Click the gear icon, find **اللغة / Language** and choose **English**. On Mac, quit and reopen the app to finish the change.

## How to use

### Three ways to listen

| I want to… | Start here | What happens |
|:---|:---|:---|
| Hear what’s on air now | **Radio → Cairo** | Join the live broadcast. Select **Today’s schedule** to see what’s on now and what follows, in Cairo time. |
| Listen to one reciter continuously | **Radio →** turn the dial to a reciter | The station starts at a random point and continues in Quran order. **New place** changes the starting point and keeps the same voice. |
| Start a particular surah from the beginning | **Mushafs →** choose a reciter **→** select a surah | You control the playback position and speed. Choose **Normal**, **1.25×** or **1.5×** in the player. |

### Try it with Al-Fatihah

1. Open **Mushafs** and choose **Al-Husary**. Use **Original edition** to narrow the list to original recordings.
2. Click **Al-Fatihah** in the surah list. Click the title in the bottom bar to open the full player.
3. Click the **moon** and choose **At the end of the surah** to listen once. For a longer session, choose 15, 30, 45, 60 or 90 minutes.
4. Click the **download arrow** beside Al-Fatihah. Once the download finishes, open **Library → Downloads → Al-Husary** to play it offline.

**Save a whole Mushaf.** Open the reciter’s page and choose **Download all** on Mac or **Download** on Windows. A Mushaf here means the reciter’s full collection of surahs. **Library → Downloads** shows how much space each collection uses.

**Keep a favorite close.** Click the heart on a reciter or Cairo Radio. Open **Library → Favorites** to return to that station or reciter.

### Controls and shortcuts

| Action | Mac | Windows |
|:---|:---|:---|
| Find a reciter or surah | <kbd>⌘</kbd> + <kbd>F</kbd> | <kbd>Ctrl</kbd> + <kbd>F</kbd> |
| Play or pause | <kbd>Space</kbd> | <kbd>Space</kbd> outside search fields and buttons |
| Start Cairo Radio | <kbd>⌘</kbd> + <kbd>L</kbd> | Select **Cairo** under **Radio** |
| Open the full player | <kbd>⇧</kbd> + <kbd>⌘</kbd> + <kbd>P</kbd> | Click the title in the bottom bar |
| Close the full player | Click the down arrow | <kbd>Esc</kbd> |
| Open Radio | <kbd>⌘</kbd> + <kbd>1</kbd> | Select **Radio** in the sidebar |
| Browse reciters | <kbd>⌘</kbd> + <kbd>2</kbd> | Select **Mushafs** in the sidebar |
| Open your library | <kbd>⌘</kbd> + <kbd>3</kbd> | Select **Library** in the sidebar |

## FAQ

<details>
<summary><b>Why did the recitation start halfway through a surah?</b></summary>

A reciter station works like a radio you’ve just tuned in to. To start at the first verse, open **Mushafs**, choose the reciter and click the surah title. The station button starts radio mode again.
</details>

<details>
<summary><b>Why can’t I move the progress bar or change the speed?</b></summary>

Those controls appear when you play a specific recording. Cairo follows the live broadcast. A reciter station lets you jump to a new random place using **New place**.
</details>

<details>
<summary><b>What works without Wi-Fi?</b></summary>

Play recordings you’ve saved under **Library → Downloads**. Save them before you go offline. The live broadcast, schedule updates and recordings you haven’t downloaded require an internet connection.
</details>

<details>
<summary><b>What can I do if Cairo Radio keeps buffering?</b></summary>

Go to **Settings → Cairo Radio broadcast → Data saver**. When your connection improves, switch back to **High quality HQ**. This setting only affects the Cairo broadcast.
</details>

<details>
<summary><b>How do I free up space?</b></summary>

Open **Library → Downloads**, select a reciter and check the saved recordings. To remove the entire collection for that reciter, choose **Delete all** and confirm. You can download it again later.
</details>

## Privacy

You can listen without an account. Favorites, listening time and downloaded audio stay on your computer. The app connects to online services for streams, recordings, schedule updates and the listener count. Update checks contact GitHub for release information and installers. While you listen, the counter receives a random session identifier and a separate daily identifier.

## Verify your download

<details>
<summary><b>Check a Mac or Windows installer against the published SHA-256 value</b></summary>

Open the folder containing your download in Terminal or PowerShell. Run the line for your file.

**Mac · Terminal**

```sh
shasum -a 256 asl-altilawa-mac-1.26.dmg
```

**Windows · PowerShell** · [Get-FileHash reference](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash)

```powershell
Get-FileHash .\asl-altilawa-setup-1.25.1-x64.exe -Algorithm SHA256
Get-FileHash .\asl-altilawa-setup-1.25.1-arm64.exe -Algorithm SHA256
```

Compare the full result with the **SHA-256** entry for the same filename on the [release page for 1.26](https://github.com/moamendaif/Asl-Al-Tilawa/releases/tag/v1.26). Letter case doesn’t matter. If the values differ, don’t open the file. A match confirms you have the published file. It doesn’t verify the publisher’s identity.
</details>

## Updates and removal

- **Manual upgrade** · If your Mac app won’t open, or you use 1.22.1 or earlier on either platform, quit the app and [install the latest version](#install) once. On Mac, choose **Replace** when prompted.
- **Automatic updates** · Enabled by default. The app checks GitHub at launch and hourly while running. It verifies signed update information and downloads the matching release in the background. Quit when you finish listening to let the update install. Your system may ask for permission.
- **Manual updates** · Open **Settings → App updates**, turn off automatic updates and choose **Check now**. On Windows, choose **Install and restart** once the download is ready. On Mac, follow the update window. You can also check manually while automatic updates are on.
- **Remove downloaded audio** · If you want to clear saved recordings, remove them in **Library → Downloads** before uninstalling.
- **Uninstall on Mac** · Quit the app and move **أصل التلاوة** from Applications to the Trash.
- **Uninstall on Windows** · Open **Settings → Apps → Installed apps**, find **أصل التلاوة** and select **Uninstall**.

## Support

Open **Support** in the sidebar to see the one-time and yearly support options and where support goes. Payments aren’t available in the desktop apps yet. To support the project now, use the [support page](https://moamendaif.github.io/support/).

[Report a problem](https://github.com/moamendaif/Asl-Al-Tilawa/issues/new) with your operating system, app version and the steps that led to it. For audio issues, include the station or the reciter and surah. Please leave personal information out of public reports.

<p align="center">
  <a href="https://moamendaif.github.io/support/"><b>Support the project</b></a> &nbsp; · &nbsp;
  <a href="https://moamendaif.github.io/apps/asl-al-tilawa/">App website</a> &nbsp; · &nbsp;
  <a href="#install">Back to downloads</a>
</p>
<p align="center">Made by <a href="https://moamendaif.github.io/"><b>Moamen Daif</b></a> · Daif Studio</p>
