+++
title = "Opening Chromium Links in Firefox"
slug = "chromium-to-firefox-extension"
date = "2026-12-03 15:00:00 UTC-08:00"
tags = "chromium, firefox, browser-extension, javascript, python, ubuntu, snap"
category = "tools"
link = "https://github.com/44digits/chromium_to_firefox_extension"
description = "A Chromium extension and small Python relay server for opening links in Firefox"
type = "text"
+++
On my personal laptop I keep Google applications, such as Gmail and Gemini, in Chromium and use Firefox for everything else.
Hopefully this prevents most websites from tracking me.
The trouble is that links I click in Gmail open in Chromium, and copying and pasting each one into Firefox is tedious.
This small Chromium extension adds an **Open link in Firefox** option to the right-click menu
and hands the link over to Firefox.

<!--TEASER_END-->

The code is on GitHub:
[https://github.com/44digits/chromium_to_firefox_extension](https://github.com/44digits/chromium_to_firefox_extension)

## The Snap Problem ##

On Ubuntu both browsers are installed as Snaps.
Snap-packaged Chromium is sandboxed more tightly than a traditional installation in `/usr/bin`:
an extension cannot simply run a shell command such as `firefox <url>`,
and Chromium can only read files in non-hidden folders under your home directory.

What Chromium *can* do is make an HTTP request to the local machine.
So the extension doesn't launch Firefox itself; it asks a small local server to do it.

## How It Works ##

There are two pieces:

1. **The extension** (`open-in-firefox.js`): a Manifest V3 service worker that registers a context-menu item for links.
   When the item is selected, it POSTs the link's URL as JSON to `http://localhost:18080/open`.
1. **The relay server** (`open-in-firefox-server.py`): a Python server, standard library only,
   bound to `127.0.0.1:18080`. It reads the URL from the request and runs `firefox <url>`.

The flow looks like this:

```
right-click link → extension → POST /open {url} → Python relay server → firefox <url>
```

The server also answers CORS preflight (`OPTIONS`) requests so that Chromium will allow the POST from the extension.

The core of the extension is only a few lines:

```javascript
chrome.contextMenus.onClicked.addListener((info, tab) => {
  if (info.menuItemId === "openInFirefox" && info.linkUrl) {
    fetch('http://localhost:18080/open', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ url: info.linkUrl })
    });
  }
});
```

## Installation ##

Clone the repository into a regular (non-hidden) folder in your home directory, such as `~/bin`,
so that Snap Chromium can read it:

```bash
mkdir -p ~/bin && cd ~/bin
git clone https://github.com/44digits/chromium_to_firefox_extension.git
```

Then load the extension in Chromium:

1. Open `chrome://extensions/`.
1. Turn on **Developer mode**.
1. Select **Load unpacked** and choose the folder containing `manifest.json`.

Start the relay server:

```bash
python3 ~/bin/chromium_to_firefox_extension/open-in-firefox-server.py
```

Now right-click any link in Chromium and choose **Open link in Firefox**.

## Starting Everything Together ##

The server must be running whenever the extension is used.
The repository includes `open-in-firefox.desktop`, a launcher that starts the server and Chromium together.
Edit its `Exec=` line to point at your copy of the repository, copy it to `~/.local/share/applications/`,
and use it from the Ubuntu dock in place of the regular Chromium icon.

## Limitations ##

This is a single-user tool built for one specific setup: Ubuntu with Snap-packaged Chromium and Firefox.
The relay server listens only on the local machine, but it doesn't authenticate requests,
so any local process that can reach port 18080 can ask it to open a URL in Firefox.
For a personal desktop that is an acceptable trade-off for a simple solution.
