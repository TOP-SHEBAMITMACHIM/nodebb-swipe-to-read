# nodebb-plugin-swipe-to-read

Swipe an unread topic sideways to **mark it as read**, right from the topic list. No need to open the topic, or to tick checkboxes and press "Mark as read".

![Swiping a topic on the Unread page](https://raw.githubusercontent.com/TOP-SHEBAMITMACHIM/nodebb-swipe-to-read/main/docs/screenshots/swipe.gif)

## Features

- **Both directions**: swipe left or right, with a finger on mobile or by dragging with the mouse on desktop.
- **Clear feedback**: a green background with a check icon appears under the row. It turns solid once you pass the threshold, and phones give a short vibration.
- **Changed your mind?** Pull back before letting go, and the row springs back into place.
- **Fast flick**: a quick, short swipe is enough, even before the threshold.
- **Native alert**: NodeBB's own "Success – Topic marked as read" alert. When you mark several topics in a row, the alerts stack on top of each other (up to 5) instead of replacing one another.
- **Matches the theme**: colours, corners and fonts come from the forum's Bootstrap variables, dark mode included.
- **18 languages**, chosen from each user's forum language: en, he, ar, fa, ru, uk, fr, de, es, it, pt, nl, pl, tr, ja, ko, zh-CN, zh-TW. Hebrew, Arabic and Persian display right to left.
- **Doesn't fight scrolling**: vertical movement scrolls as usual, and swipes that start at the screen edge are left to Android's back gesture.
- Respects `prefers-reduced-motion`.

## Installation

From the ACP: **Extend → Plugins → Find Plugins**, search for `swipe-to-read`, then install and activate. The plugin appears there once the NodeBB package manager has indexed it.

Or from the command line:

```bash
cd /path/to/nodebb
npm install nodebb-plugin-swipe-to-read
./nodebb activate nodebb-plugin-swipe-to-read
./nodebb build && ./nodebb restart
```

## Settings

**ACP → Plugins → Swipe to Read**:

| Setting | Default | Description |
|---|---|---|
| Swipe distance | 35% | How much of the row's width must be swiped (10–90) |
| Where swiping works | Unread page only | Only on `/unread`, or on every unread topic in any topic list |

## How it works

Marking uses the same call as NodeBB's built-in "Mark as read" (`topics.markAsRead` over the socket). If that fails, it falls back to `PUT /api/v3/topics/:tid/read`. Requests go only to your forum. Nothing is stored and no third-party requests are made.

After each topic is marked, the plugin fires the jQuery event `action:swipeToRead.marked` with `{ tid, row }`.

Compatible with NodeBB 3.x and 4.x and the Harmony theme. Tested on NodeBB 4.13.2.

## No server access?

There is also a **userscript** version (Tampermonkey / Violentmonkey) that any user can install. See the [GitHub repository](https://github.com/TOP-SHEBAMITMACHIM/nodebb-swipe-to-read), which also has full documentation in Hebrew.

## License

MIT
