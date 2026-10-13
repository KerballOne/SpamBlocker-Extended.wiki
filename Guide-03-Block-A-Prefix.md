# 3. Block a prefix or area code

*Calls & SMS*

Block every number that starts with the same digits, e.g. toll-free `1800` or an area code.

## Steps

1. Settings → **Number Rules** → **New**.
2. Phone Number: `1800.*` (`.*` means "anything after"). For an area code like 415, use `415.*` and turn on the 🌐 **Ignore Country Code** flag from the **#** menu, so `+1 415…` matches too.
3. Keep the **Calls** and **SMS** chips on, set **Type** to **Block**, tap **Save**.

   <img src="https://raw.githubusercontent.com/wiki/KerballOne/SpamBlocker-Extended/images/guide/rule-prefix.png" alt="Number Rule for a prefix" width="360">

## Notes

More patterns: in the app, Settings → **FAQ** → **RegEx**.

**Check it:** tap the test-tube button at the bottom right of Settings, pick the type, enter a sample and tap **Test**. The log shows which rule decided.

---

← [Previous](Guide-02-Allow-Repeat-Callers) · [Guide](Guide) · [Next](Guide-04-Block-One-Number-Everywhere) →
