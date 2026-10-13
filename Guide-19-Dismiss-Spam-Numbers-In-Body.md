# 19. Dismiss notifications that mention a spam number

*Notifications*

Scam messages often say "call us at …". Dismiss them if that number is in your Database.

## Steps

1. Settings → **Screening** → **Notifications** on, pick the apps.
2. Settings → **Basic Rules** → **Database** on, tap its button, keep the **Body** chip on (default).

   <img src="https://raw.githubusercontent.com/wiki/KerballOne/SpamBlocker-Extended/images/guide/database-dialog.png" alt="Database dialog" width="360">

## Notes

A contact's number in the Title wins over a spam number in the Body (Contacts 10 > Database 0), so messages from friends are never dismissed.

**Check it:** tap the test-tube button at the bottom right of Settings, pick the type, enter a sample and tap **Test**. The log shows which rule decided.

---

← [Previous](Guide-18-Dismiss-Unsaved-WhatsApp-Telegram) · [Guide](Guide) · [Next](Guide-20-Mute-A-Group-Chat) →
