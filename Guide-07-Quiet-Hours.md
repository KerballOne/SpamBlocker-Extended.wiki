# 7. Quiet hours: block everyone except contacts

*Calls & SMS*

At night, only contacts get through. During the day, nothing changes.

## Steps

1. Settings → **Basic Rules** → turn on **Contacts** (**Allow**, priority 10).
2. Settings → **Number Rules** → **New** → Phone Number `.*` (any number).
3. **Calls** and **SMS** chips on, **Priority** `5` (below Contacts), **Type**: **Block**.
4. Turn on **Schedule**, set e.g. **22:00 - 07:00**, keep all days on → **Save**.

   <img src="https://raw.githubusercontent.com/wiki/KerballOne/SpamBlocker-Extended/images/guide/rule-quiet-hours.png" alt="Quiet hours rule" width="360">

## Notes

**Off Time** in Basic Rules is the opposite: it *allows* everything during its hours.

**Check it:** tap the test-tube button at the bottom right of Settings, pick the type, enter a sample and tap **Test**. The log shows which rule decided.

---

← [Previous](Guide-06-Block-Spoofed-Calls-STIR) · [Guide](Guide) · [Next](Guide-08-Block-SMS-By-Keyword) →
