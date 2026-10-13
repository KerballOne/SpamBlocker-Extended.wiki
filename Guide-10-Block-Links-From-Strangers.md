# 10. Block texts with links from unknown senders

*SMS*

Phishing texts usually carry a link. Block links unless the sender is a contact.

## Steps

1. Settings → **Basic Rules** → **Contacts** on, **Allow** on with the **SMS** chip on (priority 10).
2. Settings → **Text Rules** → **New** → Text Content: `(https?://|www\.)`.
3. **SMS** chip on, **Type**: **Block**, **Priority** `0` → **Save**.

   <img src="https://raw.githubusercontent.com/wiki/KerballOne/SpamBlocker-Extended/images/guide/rule-links.png" alt="Links rule" width="360">

## Notes

Contacts (10) is checked before this rule (0), so links from contacts still arrive.

**Check it:** tap the test-tube button at the bottom right of Settings, pick the type, enter a sample and tap **Test**. The log shows which rule decided.

---

← [Previous](Guide-09-Always-Allow-Verification-Codes) · [Guide](Guide) · [Next](Guide-11-VIP-Alert-Chime) →
