# 9. Always allow verification codes

*SMS*

Never miss a login code, even from an unknown sender or during a meeting.

## Steps

1. Settings → **Text Rules** → **New** → Text Content: `(code|OTP|verification)`.
2. Chips **SMS** and **MMS** on, **Type**: **Allow**, **Priority** `30` (above every block rule, including Meeting Mode at 20) → **Save**.

   <img src="https://raw.githubusercontent.com/wiki/KerballOne/SpamBlocker-Extended/images/guide/rule-otp.png" alt="Verification code rule" width="360">

**Check it:** tap the test-tube button at the bottom right of Settings, pick the type, enter a sample and tap **Test**. The log shows which rule decided.

---

← [Previous](Guide-08-Block-SMS-By-Keyword) · [Guide](Guide) · [Next](Guide-10-Block-Links-From-Strangers) →
