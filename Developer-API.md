# Developer API (Advanced)

This page is for developers who want to integrate **Metro Madrid Mod** with other mods or systems.

---

## ⚠️ Disclaimer

The internal API may evolve between versions.  
Always check the source code for the exact method signatures and classes.

---

## 🔑 Main Classes (Example)

Some key classes:

- `GroupManager`
- `GroupData`
- `StationMetadata`
- `ActionLog`
- `BlockTracker`
- `WebServer`

---

## 🔍 Getting a Group

```java
import com.chiridev.metro.group.GroupData;
import com.chiridev.metro.group.GroupManager;

GroupData group = GroupManager.get("linea1_sur");
if (group != null) {
    group.turnOnAll(); // Example method
}