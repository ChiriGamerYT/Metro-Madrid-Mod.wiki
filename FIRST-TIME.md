---

## 4️⃣ Web Panel

Página: **Web Panel**

```markdown
# Web Panel

The **Web Panel** is the main control interface of Metro Madrid Mod.  
It allows operators to manage stations, groups, systems, alerts and automations from a browser.

---

## 🌐 Accessing the Panel

By default:

- **URL:** `http://<server-ip>:8888/`
- Example local: `http://localhost:8888/`

If you’re using a reverse proxy or a different port, adjust accordingly.

---

## 🔐 Login

The panel is protected by a **username/password** login.

- Credentials are stored in:
  - `world/metro_madrid/panel_credentials.json`
- If you delete this file and restart the server, default credentials will be regenerated.

> For security reasons, always change default credentials in production servers.

---

## 🏠 Main Dashboard

The dashboard usually contains:

- **Global overview** of stations and groups  
- **Quick actions** (e.g. global on/off)  
- **Incidents/alerts**  
- **Automation summary**

---

## 🏙️ Stations & Groups View

From this view you can:

- See all stations registered in the network  
- Inspect groups inside each station  
- Toggle:
  - Individual systems
  - Whole groups
  - Whole station

See [Stations, Groups & Systems](Stations,-Groups-&-Systems) for details.

---

## ⏱️ Automations

Automations panel lets you:

- Create timers for:
  - Specific station
  - Specific group
  - Whole network
- Choose:
  - Action (on/off/toggle, where applicable)
  - Time or frequency
- Enable/disable automations
- Run manual test actions

The panel usually displays:

- Next execution time
- Last execution result

---

## 🛰️ Diagnostics & Alerts

### Diagnostics Card

Shows:

- Stations with missing metadata
- Disabled groups
- Orphaned systems (blocks not properly linked)
- Summary of active lights/redstone

### Alerts Panel

From here you can:

- Create new alerts (e.g. “Platform B is too dark”)
- Assign responsible operator
- Add notes and resolution details
- Close/resolve alerts

---

## 🧱 Layout & UI Customization

The panel layout and preferences are stored in:

- `world/metro_madrid/panel_layout.json`

You can version this file and move your layout between servers.

> Avoid editing JSON while the server is running to prevent inconsistencies.