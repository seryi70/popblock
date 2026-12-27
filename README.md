# popblock

A Chrome extension that removes the ads on autoscout24.be. It runs on no other site.

## Install

1. Download this repository as a ZIP file and unzip it, or clone it.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and choose the folder that contains `manifest.json`.

## How it works

- `autoscout24.css` hides `s24-ad-slot`, the element that holds the ads on the results and car pages. The space it reserved closes too.
- `autoscout24.rules.json` blocks `/iassets/` on the site. A script on the page loads replacement ads from that path when it detects an ad blocker.

The extension does not block the ad networks, because that is what the script detects.
