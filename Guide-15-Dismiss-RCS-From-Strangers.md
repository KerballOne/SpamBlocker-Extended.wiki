# 15. Dismiss Google Messages / RCS notifications from strangers

*Notifications*

RCS chats are not SMS, so SMS screening never sees them. Screen their notifications instead.

## Steps

1. Settings → **Screening** → turn on **Notifications**, grant **Notification Access**.
2. Tap the app icons next to the switch and turn on **Messages**.

   <img src="https://raw.githubusercontent.com/wiki/KerballOne/SpamBlocker-Extended/images/guide/notification-apps.png" alt="Notification app picker" width="360">
3. Settings → **Basic Rules** → **Contacts** → **Non-Contacts** **Block** on with the **Title** chip on.

   <img src="https://raw.githubusercontent.com/wiki/KerballOne/SpamBlocker-Extended/images/guide/contacts-dialog.png" alt="Contacts dialog" width="360">

## Notes

A notification is dismissed when its Title is an unknown sender's number, e.g. `+1 555-123-4567`. Titles with a contact's name pass. The message stays in the app. The app may still beep briefly before it is dismissed; mute it and use [Alerts](Guide-11-VIP-Alert-Chime) if that bothers you.

**Check it:** tap the test-tube button at the bottom right of Settings, pick the type, enter a sample and tap **Test**. The log shows which rule decided.

---

← [Previous](Guide-14-Instant-Query-API) · [Guide](Guide) · [Next](Guide-16-Dismiss-Promo-Notifications) →
