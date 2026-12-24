# yeet

Manifest V3 extension that bulk unfollows Twitch channels, with a preview and a confirmation step.

## Install

1. Clone or download this repo.
2. Open `chrome://extensions/`, enable **Developer mode**, click **Load unpacked** and select the repo folder.

## Use

1. Log in to Twitch and open [your followed channels](https://www.twitch.tv/directory/following/channels)
   (or click **Open Unfollow Manager** in the extension popup). The manager appears over the page.
2. **Analyze:** scrolls the page and lists the channels it finds.
3. **Select:** tick the channels to unfollow under **All Channels**. **Move Selected** puts ticked
   channels in **Keep Following** instead. Both lists are searchable.
4. **Preview:** check the counts (the list shows the first 10 channels), then **Confirm Unfollow**.
5. **Execute:** confirm once more. Channels are unfollowed one by one and you can cancel.

Unfollowing cannot be undone. The analyzed channel list is kept in extension storage; later changes
to **Keep Following** are not saved.

The extension drives Twitch's page markup, so a Twitch redesign can break it.

## Layout

```
manifest.json
src/content/script.js          # manager UI and unfollow logic (content script)
src/content/style.css          # manager styles
src/content/html.js            # page injection helper, not loaded by the manifest
src/background/background.js   # service worker
src/popup/                     # toolbar popup: status, open manager, statistics
assets/                        # icons
```

## License

[MIT](LICENSE)
