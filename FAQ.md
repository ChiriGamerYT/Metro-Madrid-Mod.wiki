---

## 8️⃣ FAQ & Troubleshooting

Página: **FAQ & Troubleshooting**

```markdown
# FAQ & Troubleshooting

Common issues and their solutions.

---

## ❓ The web panel says "No world loaded"

**Possible causes:**

- The server is still starting.
- World load event didn’t complete correctly.

**Solutions:**

- Wait until the server is fully loaded.
- Restart the server.
- Check server logs for errors related to Metro Madrid Mod.

---

## ❓ Lights or redstone blocks don’t respond

**Check:**

1. Is the block properly configured with the Metro Customizer?
2. Does it belong to a valid **station** and **group**?
3. Is the station or group disabled in the panel?
4. Are there any diagnostics warnings about orphaned systems?

---

## ❓ I forgot the web panel password

1. Stop the server.
2. Delete: world/metro_madrid/panel_credentials.json
3. Start the server again.
4. Default credentials will be regenerated.  
(Check documentation or server logs for the current default.)

---

## ❓ The HUD doesn’t appear on my client

**Requirements:**

- Client must have the **Metro Madrid Mod** installed.
- **Fabric API** present on client.
- No conflict with other HUD mods.

Try:

- Testing with only Fabric API + Metro Madrid Mod.
- Checking logs for HUD overlay errors.

---

## ❓ JSON files look corrupted or weird

- Always stop the server before editing JSON.
- Use a proper text editor (VS Code, IntelliJ, etc.).
- If a file is completely broken, restore from a backup.

---

## ❓ Can I move my network to another server?

Yes:

1. Copy your `world/` folder (or at least `world/metro_madrid/`).
2. Install the mod and Fabric on the new server.
3. Start the server — your stations, groups and layout should load normally.

---

If you encounter bugs or have feature requests, please open an **issue** on GitHub with details and logs if possible.