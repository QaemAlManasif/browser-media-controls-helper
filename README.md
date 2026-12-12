# Browser Media Controls Helper

The small Windows helper for the **Browser Media Controls** widget for iCUE (CORSAIR XENEON EDGE) and the Browser Media Controls browser extension. It relays what is playing in your browser (from the extension) to the widget, and the widget's controls back.

It replaces the Browser Media Controls Helper module of **Qaem Hub**, which is discontinued. It uses the same port and protocol, so the widget you already have keeps working: there's nothing to update in iCUE.

**[Setup guide](SETUP.md)**: step-by-step setup and troubleshooting. Also on the QaemDev website: https://qaemdev.com/products/browser-media-controls-widget

## Install

1. **If Qaem Hub is installed, uninstall it first:** Settings > Apps > Installed apps > Qaem Hub > Uninstall. The installer refuses to run while Qaem Hub is installed.
2. Download **[the latest Browser Media Controls Helper installer (.msi)](https://github.com/QaemAlManasif/browser-media-controls-helper/releases/latest)** from Releases.
3. Open the downloaded file. It installs for your Windows account only: no administrator rights and no restart.

Windows may say "Windows protected your PC", because the installer isn't code-signed yet. Choose **More info > Run anyway**. Each release lists the file's SHA-256, so you can check you got the file published here.

## What it does on your PC

- Installs into `%LOCALAPPDATA%\BrowserMediaControls` (the same folder earlier versions used, so your settings are kept).
- Starts by your browser when the extension needs it (it is registered as the native messaging host `com.qaem.bmc_helper` for Chrome, Edge, Brave, Chromium and Firefox), and by `bmcontrols://`.
- Listens only on this PC: `127.0.0.1:21222` (widget), `127.0.0.1:21221` (extension). Nothing is reachable from the network.
- Downloads nothing and updates nothing by itself. New versions are published here as releases.

**Multi-PC** (controlling a browser on another PC) also needs a Windows Firewall rule for the helper's port, which this installer doesn't add because that takes administrator rights. Add an inbound rule for `BrowserMediaControlsHelper.exe` if you use Multi-PC.

## Uninstall

Settings > Apps > Installed apps > **Browser Media Controls Helper** > Uninstall. Your settings and log stay in `%LOCALAPPDATA%\BrowserMediaControls`; delete that folder to remove them as well.

## Support

- [Setup guide](SETUP.md)
- QaemDev website: https://qaemdev.com/products/browser-media-controls-widget
- https://qaemdev.com/products/browser-media-controls-extension

