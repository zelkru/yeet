# unfollowr

Chrome extension to manage Twitch follows: bulk unfollow with preview, confirmations, and progress tracking.

## Install

1. Clone or download this repo.
2. Open `chrome://extensions/`, enable **Developer mode**, click **Load unpacked** and select the extension folder.

## Use

1. Open the extension popup and click **Open Unfollow Manager** (or go to Twitch following).
2. **Analyze:** start analysis to load your followed channels.
3. **Select:** choose channels to unfollow; move others to "Keep following" to exclude them.
4. **Preview:** review counts and list before executing.
5. **Execute:** confirm and run; you can cancel during the process.

## Features

- Preview before unfollowing
- Multiple confirmations
- Progress tracking and cancel anytime
- Search and bulk select
- Selections saved automatically

## Tech

- Manifest V3, content scripts on Twitch, background service worker, Chrome storage.

## Structure

```
manifest.json
src/
  background/background.js   # service worker, icon clicks, notifications
  content/script.js          # injected UI: analyze/select/preview/execute
  content/html.js            # interface injection into Twitch pages
  content/style.css          # injected UI styles
  popup/popup.html           # toolbar popup
  popup/popup.js             # popup status and stats
assets/
  icon.png
  logo.png
```

## License

MIT License, see [LICENSE](LICENSE).
