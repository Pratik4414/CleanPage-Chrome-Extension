# CleanPage Chrome Extension

Lightweight **Manifest V3** Chrome extension for hiding distracting webpage elements and restoring the page when needed.

## Overview

CleanPage provides a simple popup UI with **Clean** and **Restore** controls that execute scripts only on the active tab via Chrome's `activeTab` and `scripting` permissions (no broad host permissions or background data collection).

## Tech Stack

- JavaScript (Manifest V3)
- HTML5 / CSS3
- Chrome Extensions API (`chrome.tabs`, `chrome.scripting`)

## Folder Structure

```text
CleanPage-Chrome-Extension/
├── manifest.json   # Extension manifest (v3)
├── popup.html      # Popup interface
├── popup.js        # Active-tab clean & restore handlers
├── style.css       # Popup styling
└── README.md
```

## Installation (Developer Mode)

1. Clone this repository:
   ```bash
   git clone https://github.com/Pratik4414/CleanPage-Chrome-Extension.git
   ```
2. Open Chrome and navigate to `chrome://extensions/`.
3. Enable **Developer mode** (top-right toggle).
4. Click **Load unpacked** and select the `CleanPage-Chrome-Extension` folder.

## Usage

1. Open a webpage you want to simplify.
2. Click the **CleanPage** icon in the Chrome toolbar.
3. Use **Clean** to hide clutter elements or **Restore** to bring them back.

## Permissions

- `activeTab` — grants temporary access to the currently active tab only when the user clicks the extension icon.
- `scripting` — injects the clean/restore function into the active tab.

## Limitations

- Works only on standard web pages (restricted Chrome pages like `chrome://` and the Chrome Web Store block script injection).
- No automated tests or custom icon assets are included yet.

## Future Improvements

- Add extension icons (`16x16`, `48x48`, `128x128`) and configurable site rules.
- Persist per-site preferences using `chrome.storage.sync`.
