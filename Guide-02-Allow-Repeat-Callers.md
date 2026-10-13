# 2. Let an unknown caller through if they call twice

*Calls*

Block unknown numbers, but let a real person through when they call again within a few minutes.

## Steps

1. Set up [Block calls from unknown numbers](Guide-01-Block-Unknown-Callers).
2. Settings → **Basic Rules** → turn on **Repeated Call**, then tap its button (e.g. **5 Min**).
3. Set **Max Interval** (minutes) and **Repeat Times** (1 = the second call gets through).

   <img src="https://raw.githubusercontent.com/wiki/KerballOne/SpamBlocker-Extended/images/guide/repeated-call-dialog.png" alt="Repeated Call dialog" width="360">

## Notes

Repeated Call has priority **10**, higher than Non-Contacts (**0**), so it wins. **Include SMS** also counts a text from that number as a first attempt.

**Check it:** tap the test-tube button at the bottom right of Settings, pick the type, enter a sample and tap **Test**. The log shows which rule decided.

---

← [Previous](Guide-01-Block-Unknown-Callers) · [Guide](Guide) · [Next](Guide-03-Block-A-Prefix) →
