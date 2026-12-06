# XKik

> Historical Xposed module for Kik. Preserved for reference; the compatibility information and features below describe the original project, not current Kik or Android support. Original upstream: `xkik-dev/XKik` (no longer accessible through GitHub at the time of review); see the preserved [motatoes/XKik fork](https://github.com/motatoes/XKik). See [LICENSE](LICENSE) for GPL-3.0 terms.

![Android](https://img.shields.io/badge/Android-Xposed-3DDC84) ![Status](https://img.shields.io/badge/Status-Historical%20fork-64748b)

## My contribution (2017)

Implemented a chat-background customization feature spanning persisted settings, the visual configuration UI and Xposed runtime hooks. Multiple selected images can be randomized per chat. The contribution integrates a user-facing setting into the behavior of an existing third-party Android application rather than modifying its source directly.

This is a contribution to the historical upstream project, not a claim of authorship of the entire module or current compatibility.

## Historical compatibility

| Channel | Original Kik version |
| --- | --- |
| Stable | 11.33.0.18125 |
| Beta | 11.22.1.1600 |

Current Android and Kik compatibility has not been verified.

## Original feature list

### Accounts
* **BETA** Multiple account manager

### Chat
* Fake Camera
* Longer Camera record time
* Block Read Receipts
* Block Typing Receipts
* See who's reading your messages in group chats

### Media
* Make media un-savable
* Make media un-forwardable
* Make video auto-loop
* Make video auto-play
* Make video auto-mute
* Remove the GIF filter

### Visual
* Small color tweaks
* Small text tweaks
* Using exact dates instead of approximations like "3 minutes ago"

### Technical
* Kik dev features (risky)

### Smileys
* Add someone's smiley by tapping it in chat
* Add smiley by ID
* Smiley manager for added smileys

## Attribution

Kik is a third-party product. XKik is independent and is not affiliated with, authorized, maintained, sponsored or endorsed by Kik Interactive Inc. or its affiliates.