# XKik

> Historical Xposed module for Kik. Preserved for reference; the compatibility information and features below describe the original project, not current Kik or Android support. Original upstream: [xkik-dev/XKik](https://github.com/xkik-dev/XKik). See [LICENSE](LICENSE) for GPL-3.0 terms.

![Android](https://img.shields.io/badge/Android-Xposed-3DDC84) ![Status](https://img.shields.io/badge/Status-Historical%20fork-64748b)

## My contribution (2017)

Implemented custom chat background images, including randomized selection per chat when multiple images are configured. The change spans settings, the visual configuration screen and Xposed hooks. See the [original contribution](https://github.com/alroy214/XKik/commit/1f741697680406ec47570eac4afa953a2f595c02). This describes historical code, not verified current compatibility.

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
* Add smiley by ID (See <a href="https://github.com/xkik-dev/XKik/wiki/Smileys">here</a> for more about that)
* Smiley manager for added smileys

<br>
<h3>KIK is the property of KIK INTERACTIVE INC. XKik is in no way affiliated with, authorized, maintained, 
sponsored or endorsed by KIK INTERACTIVE INC or any of its affiliates or subsidiaries. This is an independent application.</h3>