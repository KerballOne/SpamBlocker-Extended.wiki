# 8. Block spam SMS by keyword

*SMS*

Block texts that contain typical spam words.

## Steps

1. Settings → **Screening** → turn on **SMS/MMS**. Turn off your SMS app's own notifications to avoid duplicates.
2. Settings → **Text Rules** → **New** → Text Content: `(prize|winner|claim now)` (`|` means "or").
3. Chips **SMS** and **MMS** on, **Type**: **Block** → **Save**.

   <img src="https://raw.githubusercontent.com/wiki/KerballOne/SpamBlocker-Extended/images/guide/rule-keywords.png" alt="Keyword Text Rule" width="360">

## Notes

Text Rules match anywhere in the message (the **…** Contains flag) and ignore case. A blocked SMS stays in your SMS app; it is only not notified.

**Check it:** tap the test-tube button at the bottom right of Settings, pick the type, enter a sample and tap **Test**. The log shows which rule decided.

---

← [Previous](Guide-07-Quiet-Hours) · [Guide](Guide) · [Next](Guide-09-Always-Allow-Verification-Codes) →
