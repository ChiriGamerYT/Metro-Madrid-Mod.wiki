# Stations, Groups & Systems

This page explains how **stations**, **groups** and **systems** work together inside Metro Madrid Mod.

---

## 🏙️ Stations

A **station** is a logical area of your metro network.

Examples:

- `sol`
- `gran_via`
- `nuevos_ministerios`

Stations:

- Group related systems together
- Provide a level of control (turn everything off at that station)
- Store metadata (name, zone, description, etc.)

---

## 🗂️ Groups

A **group** is a set of systems inside a station.

Examples:

- `main_lights` (general lighting)
- `platform_lights`
- `access_corridors`
- `emergency_lights`

Groups allow:

- Selective control (turn off only platform lights)
- Organization inside complex stations
- Targeted automations

---

## ⚙️ Systems

A **system** is a concrete block or element that can be controlled.

Examples:

- Metro light block
- Metro redstone block
- Future system types (doors, signals, etc.)

Each system belongs to:

- 1 station
- 1 group
- 1 type (light/redstone/…)

---

## 🔗 Linking Blocks

To link blocks to the network:

1. Place a compatible block (e.g. metro light).
2. Use **Metro Customizer** item on the block.
3. Choose:
   - Station
   - Group
   - System type
4. Confirm.

The block now appears in:

- Station/group tree
- Diagnostics
- Automation targets

---

## 🧹 Maintenance & Cleanup

Using the web panel, you can:

- Temporarily disable a group or station
- Remove systems from groups
- Check for systems without valid metadata (shown in diagnostics)

Always use the panel or in-game tools instead of manually editing JSON, unless you know what you are doing.