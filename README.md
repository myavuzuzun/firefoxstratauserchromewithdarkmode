# Firefox 2009 Strata `userChrome.css` (with Dark Mode & Private Mode)

A Firefox `userChrome.css` setup based on [FF3 Strata userchrome by matthewmx86](https://github.com/matthewmx86/RetroThemesFirefox), updated with:
- **Switchable Light & Dark Mode**: Original warm XP/Strata beige (`#ece9d8`) in Light mode, and a subtle warm mid-charcoal (`#4a4945`) palette in Dark mode.
- **Private Window Support**: Fixes dark/purple theme bleed, unreadable inputs, and adds a subtle plum-charcoal tint (`#4a4650`) with a compact Private Browsing badge.
- **Windows XP-Era Menus & Context Menus**: Sharp `0px` corners, crisp `1px` borders and separators, compact menu items, and `widget.windows.mica.popups = 0` to disable Windows 11 DWM popup rounding.
- **Classic Status Bar (`statusbar.css`)**: Bottom `23px` status bar with `Mozilla Firefox` label, padlock indicator, and resize grip.

---

## Screenshots

### Dark Mode (Context Menu)
![Dark Mode Context Menu](screenshots/dark-context-menu.jpg)

### Dark Mode (App Menu)
![Dark Mode App Menu](screenshots/dark-app-menu.jpg)

### Light Mode
![Light Mode](screenshots/light-mode.png)

### Private Mode
![Private Mode](screenshots/private-mode.png)

---

## Files Included
- `chrome/userChrome.css` — Main Strata Light, Dark, Private, and XP Menu styles
- `chrome/statusbar.css` — Classic bottom status bar and padlock/resize grip
- `chrome/images/` — Classic Strata PNG icons and textures (`back.png`, `forward.png`, `reload.png`, `stop.png`, `home.png`, `padlock_*.png`, `resize.png`, `tabstoolbar.png`, `urlbar_border*.png`, etc.)
- `user.js` — Enables `toolkit.legacyUserProfileCustomizations.stylesheets`, disables Windows 11 Mica/rounded popups (`widget.windows.mica.popups = 0`), and keeps `browser.tabs.inTitlebar` user-controllable

---

## Installation

1. Open `about:support` in Firefox and click **Open Folder** (Windows) or **Open Directory** (Linux) next to **Profile Folder**.
2. Copy the `chrome/` folder and `user.js` from this repository into your Firefox profile folder.
3. Restart Firefox completely.

### Platform Notes
- **Windows 11**: `user.js` sets `widget.windows.mica.popups = 0` so right-click and app menus stay square instead of being rounded by Windows 11 DWM.
- **Linux** (`~/.mozilla/firefox/<profile>/`, Flatpak `~/.var/app/org.mozilla.firefox/.mozilla/firefox/<profile>/`, or Snap `~/snap/firefox/common/.mozilla/firefox/<profile>/`):
  - Windows-specific preferences in `user.js` are safely ignored.
  - All `images/*.png` filenames are lowercase for case-sensitive filesystems.
  - *(Optional)* To disable GTK overlay scrollbars on Linux, add `user_pref("widget.gtk.overlay-scrollbars.enabled", false);` to `user.js`.

### Switching Between Light and Dark Strada
- Follow your OS Light/Dark mode via Firefox's **System theme — auto**, or switch manually under **Settings → Extensions & Themes → Themes** (**Light** / **Dark**).
