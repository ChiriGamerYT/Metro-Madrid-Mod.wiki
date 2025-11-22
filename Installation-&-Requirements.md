# Installation & Requirements

This page describes how to install **Metro Madrid Mod** on your client and/or server.

---

## ✅ Requirements

- **Minecraft:** 1.20.1  
- **Mod loader:** Fabric  
- **Fabric API:** latest compatible version for 1.20.1  
- **Java:** 17 or higher (recommended for modern servers)

---

## 💻 Client Installation

If you want to see the HUD, use the Metro Customizer, and connect to servers running the mod:

1. Install **Fabric Loader 1.20.1** using the official Fabric installer.
2. Download **Fabric API** for 1.20.1.
3. Download **Metro Madrid Mod** from Modrinth:
   - https://modrinth.com/project/aJCqkdPD
4. Place both `fabric-api` and `metro-madrid-mod` `.jar` files in your `mods/` folder.
5. Launch Minecraft with the **Fabric** profile.

---

## 🖥️ Server Installation

1. Download a **Fabric server** for Minecraft 1.20.1.
2. Run the server once to generate files.
3. Install **Fabric API** and **Metro Madrid Mod** by placing their `.jar` files in the `mods/` folder.
4. (Optional but recommended) Configure:
   - JVM arguments for performance  
   - A reverse proxy (Nginx/Caddy) if exposing the web panel  

---

## 🌐 Web Panel Port & Network

By default, the mod starts an **embedded HTTP server** for the web panel:

- Default **port:** `8888`  
- Bind address: `0.0.0.0` (can be restricted with firewall/OS settings)

You can:

- Access the panel from a browser:  
  `http://<server-ip>:8888/`
- Put it behind a reverse proxy for HTTPS.

Check the [Web Panel](Web-Panel) page for more details.

---

## 🔁 Updating the Mod

1. Stop the server.
2. Replace the old mod `.jar` with the new one.
3. Start the server again.

**Important:**  
Do not edit JSON data files while the server is running.  
Always keep backups of your world and `world/metro_madrid/` folder before updates.