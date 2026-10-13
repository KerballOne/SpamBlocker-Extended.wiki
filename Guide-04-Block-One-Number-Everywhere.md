# 4. Block one specific number everywhere

*Calls, SMS & Notifications*

Block a single number for calls, texts and app notifications, even if it calls twice.

## Steps

1. Fastest: in the **Calls**, **SMS/MMS** or **Notifications** tab, long-press the record → **Add to regex rule**.

   <img src="https://raw.githubusercontent.com/wiki/KerballOne/SpamBlocker-Extended/images/guide/history-menu.png" alt="History long-press menu" width="360">
2. Or: Settings → **Number Rules** → **New**, type the number, e.g. `5551234567`.
3. Turn on 🌐 **Ignore Country Code** from the **#** menu, so `+1 555-123-4567` matches too.
4. Turn on all chips: **Calls**, **SMS**, **MMS**, **Title**, **Body**. Set **Priority** to **15** (above Repeated Call and Contacts, 10). **Type**: **Block** → **Save**.

   <img src="https://raw.githubusercontent.com/wiki/KerballOne/SpamBlocker-Extended/images/guide/rule-one-number.png" alt="Number Rule for one number" width="360">

**Check it:** tap the test-tube button at the bottom right of Settings, pick the type, enter a sample and tap **Test**. The log shows which rule decided.

---

← [Previous](Guide-03-Block-A-Prefix) · [Guide](Guide) · [Next](Guide-05-Block-Known-Spam-Numbers) →
