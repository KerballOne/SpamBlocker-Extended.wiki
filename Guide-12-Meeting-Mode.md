# 12. Decline calls during video meetings

*Calls & SMS*

While a meeting app is in a call, calls are declined automatically.

## Steps

1. Settings → **Basic Rules** → **Meeting Mode** → tap the arrow.
2. Turn on your meeting apps (Zoom, Teams, Meet…).

   <img src="https://raw.githubusercontent.com/wiki/KerballOne/SpamBlocker-Extended/images/guide/meeting-mode.png" alt="Meeting Mode app list" width="360">

## Notes

It works by detecting the app's active call (a foreground service). Priority **20**, so it also beats Contacts. Give a rule a priority above 20 to let someone through anyway.

**Check it:** tap the test-tube button at the bottom right of Settings, pick the type, enter a sample and tap **Test**. The log shows which rule decided.

---

← [Previous](Guide-11-VIP-Alert-Chime) · [Guide](Guide) · [Next](Guide-13-Recent-Apps) →
