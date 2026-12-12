# Set up the Browser Media Controls widget

> The widget's page on the QaemDev website: **[qaemdev.com/products/browser-media-controls-widget](https://qaemdev.com/products/browser-media-controls-widget)**. For importing any widget into iCUE, see [Install an iCUE widget on the XENEON EDGE](https://qaemdev.com/guides/install-icue-widget); for media widgets in general, see [XENEON EDGE Spotify widget](https://qaemdev.com/guides/xeneon-edge-spotify).

Browser Media Controls brings your browser's media to your CORSAIR XENEON EDGE, with live artwork, live progress and full touch control over every media tab you have open: YouTube, YouTube Music, the Spotify web player, Twitch and more. It needs three parts:

1. **The Browser Media Controls browser extension**, which reads the media playing in your tabs.
2. **Browser Media Controls Helper**, the free Windows app in this repo, which passes it between the extension and the widget.
3. **The widget** on your XENEON EDGE.

Widgets you imported before the helper came out may still say **Qaem Hub** in their messages; they mean Browser Media Controls Helper.

## Before you start

> **What you need**
>
> - **A CORSAIR XENEON EDGE with iCUE**, on Windows 10 or later, 64-bit.
> - **Chrome, Edge, Brave, another Chromium browser, or Firefox.**
> - **The widget** (`.icuewidget`) from the [Elgato Marketplace](https://marketplace.elgato.com/product/browser-media-controls-ce947586-9d98-46cb-bba6-83e9106cd163) or [qaemdev.com](https://qaemdev.com/products/browser-media-controls-widget).

## Step 1: Install Browser Media Controls Helper

1. **If Qaem Hub is installed, uninstall it first:** Settings > Apps > Installed apps > Qaem Hub > Uninstall. Do the same for a "Browser Media Controls Module" app from qaemdev.com. The installer refuses to run while Qaem Hub is installed.
2. Download the latest **Browser Media Controls Helper** installer (`.msi`) from [Releases](https://github.com/QaemAlManasif/browser-media-controls-helper/releases/latest).
3. Open the downloaded file. It installs for your Windows account only: no administrator rights and no restart.

> **Expect a SmartScreen warning**
>
> The installer isn't code-signed yet, so Windows may say **Windows protected your PC**. Click **More info**, then **Run anyway**. Each release lists the file's SHA-256, so you can check you got the file published there.

There's nothing to configure and no window. Your browser starts the helper by itself whenever the extension needs it, and it stops when the browser closes. If you used the widget before, your settings are kept: the helper uses the same folder and ports as before.

## Step 2: Add the browser extension

- **Chrome, Edge, Brave and other Chromium browsers:** [Browser Media Controls on the Chrome Web Store](https://chromewebstore.google.com/detail/browser-media-controls/cfahigpbeoiogheojkdmiebfcampoffa).
- **Firefox:** [Browser Media Controls on Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/browser-media-controls/).

If your browser was open while you installed the helper, restart it once so it finds the helper.

## Step 3: Import the widget in iCUE

1. Double-click the `.icuewidget` file. iCUE picks it up and imports it.
2. If nothing happens, open iCUE, go to the **Widgets** panel for your EDGE, use the **+** button and choose the file.
3. Drag **Browser Media Controls** onto a screen area and pick a size.

Full details: [Install an iCUE widget on the XENEON EDGE](https://qaemdev.com/guides/install-icue-widget).

## Step 4: Play something

Start a video or a song in a browser tab. The widget shows its artwork, title and progress, and you can:

- **Play and pause** with a tap, and skip to the next or previous track.
- **Seek** with a configurable step, or drag the progress bar.
- **Set the volume** or mute.
- **Switch between media tabs**, focus one or close it.

## Troubleshooting

### The widget says "Waiting for your browser…"

The widget can't reach the helper. Usually that just means no browser with the extension is open.

- Open your browser. The extension starts the helper, and the widget connects within a few seconds.
- Tap **Start helper** on the widget to start the helper without a browser.
- Check that **Browser Media Controls Helper** is installed (Settings > Apps > Installed apps). If it isn't, install it as in Step 1. Qaem Hub isn't needed any more.
- Installed the helper while the browser was open? Restart the browser once.

### The widget says "No media playing"

The widget is connected, but no tab is playing media. Start something, or check that the extension is turned on for that site in your browser's extension settings.

### The installer says Qaem Hub is installed

Uninstall Qaem Hub first (Settings > Apps > Installed apps > Qaem Hub > Uninstall), then run the helper's installer again.

### Multi-PC: controlling a browser on another PC

The helper only listens on your own PC. Multi-PC also needs a Windows Firewall inbound rule for `BrowserMediaControlsHelper.exe`, which the installer doesn't add because that takes administrator rights.

### Still stuck?

The helper's log is in `%LOCALAPPDATA%\BrowserMediaControls`. [Report a bug](https://qaemdev.com/report-bug?product=browser-media-controls-widget) on qaemdev.com.

## Privacy

What's playing travels from the extension to the helper and the widget on your own PC, on `127.0.0.1` only. Nothing goes to any server, and the helper never updates itself.

## Uninstall

Go to Settings > Apps > Installed apps > **Browser Media Controls Helper** > Uninstall. Its settings and log stay in `%LOCALAPPDATA%\BrowserMediaControls`; delete that folder to remove them as well. Remove the extension from your browser, and the widget from iCUE, separately.

---

More help: [Browser Media Controls Widget on qaemdev.com](https://qaemdev.com/products/browser-media-controls-widget) · [the browser extension](https://qaemdev.com/products/browser-media-controls-extension) · [all QaemDev guides](https://qaemdev.com/guides)
