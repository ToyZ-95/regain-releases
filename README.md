<p align="center">
  <img src="assets/banner.jpg" alt="Regain: Cultivating Focus, Nurturing Time, Reclaiming Life" width="100%"/>
</p>

# Regain

> A fast, customizable Android launcher you can make your own: a calm home screen, folders, themes,
> and optional tools to take back your attention and time.

<p align="center">
  <a href="https://toyz-95.github.io/regain-releases/"><b>⬇ Download the APK</b></a> ·
  <a href="https://github.com/ToyZ-95/regain-releases/releases/latest">Latest release</a> ·
  <a href="https://github.com/ToyZ-95/regain-releases/releases">All versions</a>
</p>

Regain starts calm and clean: a live clock, your favorite apps and folders, and a fast searchable
drawer. You decide how much more to add, and optional tools such as hiding apps help you cut down on
screen time.

This repository hosts the **official, signed APK releases** and the download website for Regain.

---

## Screenshots

<table>
<tr>
<td><img src="assets/home-screen.jpg" width="200" alt="Home screen with a large clock, the date and favorite apps and folders as plain text"/></td>
<td><img src="assets/quick-menu.jpg" width="200" alt="Long-press quick menu with Edit Favorites, New Folder, Arrange Home and Regain Settings"/></td>
<td><img src="assets/folder-popup.jpg" width="200" alt="Folder popup listing its apps"/></td>
<td><img src="assets/new-folder.jpg" width="200" alt="Create a new folder by naming it and ticking apps"/></td>
</tr>
<tr>
<td align="center">Home screen</td>
<td align="center">Quick menu</td>
<td align="center">Folder popup</td>
<td align="center">New folder</td>
</tr>
<tr>
<td><img src="assets/live-search.jpg" width="200" alt="Live search filtering apps as you type"/></td>
<td><img src="assets/edit-favorites.jpg" width="200" alt="Edit favorites list with checkboxes and a home-slot counter"/></td>
<td><img src="assets/settings-appearance.jpg" width="200" alt="Settings: theme mode, overlay opacity and home screen transition"/></td>
<td><img src="assets/settings-home.jpg" width="200" alt="Settings: favorite apps, folders, arrange home and hidden apps"/></td>
</tr>
<tr>
<td align="center">Live search</td>
<td align="center">Edit favorites</td>
<td align="center">Appearance</td>
<td align="center">Home settings</td>
</tr>
</table>

---

## Features

- **Calm home screen**: a large live clock, the date, and your favorite apps and folders.
- **A real launcher**: set Regain as your phone's default Home app.
- **Alphabetical app drawer**: swipe up for every installed app, with live search. The keyboard opens automatically and you can pull down to close.
- **Edit favorites**: choose your favorites; changes appear on the home screen instantly.
- **Folders**: group apps into one home row; tap it to open a popup with its apps, and reorder everything in Arrange Home.
- **Hide apps**: hide them from the home screen, drawer and favorites, and manage them in Settings → Hidden Apps.
- **Quick menu**: long-press the home screen, or any app, for App Info, favorite and hide actions.
- **Themes**: Light, Dark, AMOLED (true black), Dynamic Color (Android 12+) and Follow System.
- **In-app updates**: check for a new version in Settings → About & updates. Regain downloads it, verifies it and hands it to Android to install.
- **Subtle haptics** on key interactions.

Coming next: swipe gestures, smarter search, optional icons and widgets, plus tools like a mindful pause and focus modes.

---

## Install

**Requirements:** Android 9 or newer.

1. Download the APK from the [website](https://toyz-95.github.io/regain-releases/) or the [latest release](https://github.com/ToyZ-95/regain-releases/releases/latest).
2. Open the downloaded file. If asked, allow your browser to **install unknown apps**.
3. Google Play Protect may warn that the app is from an unknown developer, because Regain is not on the Play Store yet. Tap **More details → Install anyway**.
4. Press your phone's **Home** button, choose **Regain**, then **Always**.

### Update, switch back, uninstall

- **Update:** use **Settings → About & updates** inside Regain, or install a newer APK over the old one. Your favorites and settings stay.
- **Switch back to your old launcher:** Android Settings → Apps → Default apps → Home app.
- **Uninstall:** switch launchers first, then uninstall Regain like any other app.

---

## Verify your download

Every official build is signed with the same certificate. Its SHA-256 fingerprint is:

```
45:EA:B2:7C:FB:DD:06:B9:F1:5C:FE:87:E4:58:EA:F5:72:9D:28:8F:2A:01:7C:65:72:FD:21:B6:6E:BE:04:19
```

Check the signing certificate (Android SDK build-tools):

```bash
apksigner verify --print-certs regain.apk
```

Check the file was not corrupted (put the matching `.sha256` file from the same release in the same folder):

```bash
shasum -a 256 -c regain.apk.sha256
```

Android also enforces this itself: an APK signed with a different certificate cannot install over Regain.

---

## Privacy

- No ads, no analytics, no trackers.
- The only network use is checking this project's public release information so Regain can tell you when an update exists. Nothing about you or your apps is sent.

---

## Release notes

Release notes for every version are on the [Releases page](https://github.com/ToyZ-95/regain-releases/releases).

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/ToyZ-95/regain-releases/issues).
