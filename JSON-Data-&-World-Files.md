# JSON Data & World Files

Metro Madrid Mod uses JSON files to persist all data per-world.

---

## 📁 Storage Location

All data is stored inside:
/world/metromadrid

Core files include:

- `metro_madrid.json`
- `panel_credentials.json`
- `panel_layout.json`

---

## 📄 metro_madrid.json

Contains:

- Stations
- Groups
- Systems
- Metadata

This is the main data file representing the current network.

### Recommended:

- **Do not edit while the server is running.**
- Use version control (Git) or regular backups.
- Use the web panel and in-game tools for most operations.

---

## 🔐 panel_credentials.json

Contains:

- Web panel usernames/password hashes
- Basic access control configuration

If you **delete** this file and restart the server:

- Default credentials will regenerate.
- Use this as a recovery method if you lose access.

---

## 🎨 panel_layout.json

Contains:

- Panel layout
- UI preferences
- Panel configuration

You can:

- Copy this file between servers to reuse layouts.
- Commit it to Git to version panel setups.

---

## 🔁 Migration & Backups

To move your Metro Madrid network to another server:

1. Copy your world folder (or at least `world/metro_madrid/`).
2. Ensure the target server has the same mod version (or a compatible one).
3. Start the new server.

For safe backups:

- Stop the server.
- Zip/compress the `world/` folder (including `world/metro_madrid/`).
- Store backups in a safe location.

Never edit JSON files using tools that might corrupt formatting (e.g. text editors with weird encodings).