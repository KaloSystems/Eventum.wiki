
---

## 🔧 Configuration

The global `config.yml` is generated automatically on first start:

```yaml
# Eventum configuration

# Default fallback world for events without their own fallback_world setting.
default-fallback-world: "world"

Eventum automatically creates the following folder structure for your event:


---

## 2️⃣ Inspect the event.json

Open `plugins/Eventum-Core/events/summer/event.json`.

A freshly created event looks like this:

```json
{
  "id": "summer",
  "name": "Summer Event",
  "version": "1.0.0",
  "description": "",
  "modules": []
}

/eventum list

`ᴇᴠᴇɴᴛᴜᴍ › Events (1)`
  `› summer | Summer Event | LOADED`

/eventum info summer

`ᴇᴠᴇɴᴛᴜᴍ › Event Information`
  `› ID:          summer`
  `› Name:        Summer Event`
  `› Version:     1.0.0`
  `› Description: —`
  `› Status:      LOADED`
  `› Folder:      plugins/Eventum-Core/events/summer`

/eventum start summer

`ᴇᴠᴇɴᴛᴜᴍ › Event Summer Event was started.`
