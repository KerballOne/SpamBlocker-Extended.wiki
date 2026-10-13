# Guide

Step-by-step setups for common goals. Each one takes a minute.

**Before you start:** turn on what you want screened under Settings → **Screening**: **Calls**, **SMS/MMS**, **Notifications**.

<img src="https://raw.githubusercontent.com/wiki/KerballOne/SpamBlocker-Extended/images/guide/screening.png" alt="Screening section" width="360">

Rules are checked by **priority**, highest first; the first match decides. By default allow rules (Contacts, Repeated Call…) are **10** and block rules (Non-Contacts, Database, STIR) are **0**, so allow wins.

<img src="https://raw.githubusercontent.com/wiki/KerballOne/SpamBlocker-Extended/images/guide/basic-rules.png" alt="Basic Rules" width="360">

| # | Goal | For |
|---|---|---|
| 1 | [Block calls from unknown numbers](Guide-01-Block-Unknown-Callers) | Calls |
| 2 | [Let an unknown caller through if they call twice](Guide-02-Allow-Repeat-Callers) | Calls |
| 3 | [Block a prefix or area code](Guide-03-Block-A-Prefix) | Calls & SMS |
| 4 | [Block one specific number everywhere](Guide-04-Block-One-Number-Everywhere) | Calls, SMS & Notifications |
| 5 | [Block known spam numbers (Database)](Guide-05-Block-Known-Spam-Numbers) | Calls, SMS & Notifications |
| 6 | [Block calls that fail carrier verification (STIR)](Guide-06-Block-Spoofed-Calls-STIR) | Calls |
| 7 | [Quiet hours: block everyone except contacts](Guide-07-Quiet-Hours) | Calls & SMS |
| 8 | [Block spam SMS by keyword](Guide-08-Block-SMS-By-Keyword) | SMS |
| 9 | [Always allow verification codes](Guide-09-Always-Allow-Verification-Codes) | SMS |
| 10 | [Block texts with links from unknown senders](Guide-10-Block-Links-From-Strangers) | SMS |
| 11 | [Chime only for a VIP](Guide-11-VIP-Alert-Chime) | Notifications |
| 12 | [Decline calls during video meetings](Guide-12-Meeting-Mode) | Calls & SMS |
| 13 | [Allow callbacks after using an app](Guide-13-Recent-Apps) | Calls |
| 14 | [Look up unknown numbers online](Guide-14-Instant-Query-API) | Calls & SMS |
| 15 | [Dismiss Google Messages / RCS notifications from strangers](Guide-15-Dismiss-RCS-From-Strangers) | Notifications |
| 16 | [Dismiss promo notifications by keyword](Guide-16-Dismiss-Promo-Notifications) | Notifications |
| 17 | [Dismiss spam voicemails](Guide-17-Dismiss-Spam-Voicemails) | Notifications |
| 18 | [Dismiss WhatsApp / Telegram messages from unsaved numbers](Guide-18-Dismiss-Unsaved-WhatsApp-Telegram) | Notifications |
| 19 | [Dismiss notifications that mention a spam number](Guide-19-Dismiss-Spam-Numbers-In-Body) | Notifications |
| 20 | [Mute a group chat or sender by name](Guide-20-Mute-A-Group-Chat) | Notifications |

## Test any setup

Tap the test-tube button at the bottom right of Settings. Pick **Call**, **SMS** or **Notification**, enter a sample, tap **Test**.

<img src="https://raw.githubusercontent.com/wiki/KerballOne/SpamBlocker-Extended/images/guide/rule-testing.png" alt="Rule Testing" width="360">

<img src="https://raw.githubusercontent.com/wiki/KerballOne/SpamBlocker-Extended/images/guide/rule-testing-result.png" alt="Test result" width="360">

Every screened call, SMS and notification is also listed in the **Calls**, **SMS/MMS** and **Notifications** tabs with the reason.

<img src="https://raw.githubusercontent.com/wiki/KerballOne/SpamBlocker-Extended/images/guide/history-notification.png" alt="History record" width="360">

