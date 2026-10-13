# 6. Block calls that fail carrier verification (STIR)

*Calls*

Block calls your carrier marks as spoofed.

## Steps

1. Settings → **Basic Rules** → turn on **STIR**.
2. Optional: tap its button → **Include Unverified** to also block calls the carrier could not verify.

   <img src="https://raw.githubusercontent.com/wiki/KerballOne/SpamBlocker-Extended/images/guide/stir-dialog.png" alt="STIR dialog" width="360">

## Notes

Needs Android 11+ and carrier support. Only turn on **Include Unverified** where your carrier verifies most calls, or real calls may be blocked.

**Check it:** tap the test-tube button at the bottom right of Settings, pick the type, enter a sample and tap **Test**. The log shows which rule decided.

---

← [Previous](Guide-05-Block-Known-Spam-Numbers) · [Guide](Guide) · [Next](Guide-07-Quiet-Hours) →
