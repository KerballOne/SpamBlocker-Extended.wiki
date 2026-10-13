# 14. Look up unknown numbers online

*Calls & SMS*

Ask an online spam database about numbers that none of your rules decided.

## Steps

1. Settings → **Integrations** → **Query API** → **New** → pick a preset (e.g. **PhoneBlock**) or **Customize**.

   <img src="https://raw.githubusercontent.com/wiki/KerballOne/SpamBlocker-Extended/images/guide/query-api-new.png" alt="Query API presets" width="360">
2. Follow the preset's steps, e.g. get or enter an API token.

   <img src="https://raw.githubusercontent.com/wiki/KerballOne/SpamBlocker-Extended/images/guide/query-api-token.png" alt="Token dialog" width="360">

## Notes

Instant Query has priority **-1**: it only runs after all local rules passed, and needs internet (not in the no-internet build).

**Check it:** tap the test-tube button at the bottom right of Settings, pick the type, enter a sample and tap **Test**. The log shows which rule decided.

---

← [Previous](Guide-13-Recent-Apps) · [Guide](Guide) · [Next](Guide-15-Dismiss-RCS-From-Strangers) →
