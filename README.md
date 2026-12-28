# popblock

A Chrome extension that removes the ads on autoscout24.be and the pop-up and side ads on liga.net and its sections, such as news.liga.net and biz.liga.net. It runs on no other site.

## Install

1. Download this repository as a ZIP file and unzip it, or clone it.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and choose the folder that contains `manifest.json`.

## How it works

- `autoscout24.css` hides `s24-ad-slot`, the element that holds the ads on the results and car pages. The space it reserved closes too.
- `autoscout24.rules.json` blocks `/iassets/` on the site. A script on the page loads replacement ads from that path when it detects an ad blocker.
- `liga.css` hides the ad slots, the background ad, the subscription banner in the sidebar and the ads that float over the page on liga.net. It also removes the gap that the background ad leaves at the top.
- `liga.rules.json` blocks two servers on liga.net. One is LIGA's campaign server, which serves its subscription pop-up. The other serves replacement ads when another ad blocker stops the normal ones.

The extension does not block the ad networks themselves, because scripts on both sites look for blocked ads.
