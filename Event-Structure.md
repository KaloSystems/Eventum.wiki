Event Structure
Every Eventum event lives in its own directory under plugins/Eventum-Core/events/ .
Folder Structure
plugins/
└── Eventum-Core/
└── events/
└── summer/
├── event.json
├── world/
└── plugins/
Path Description
event.json Event configuration
world/ Optional world data
plugins/ Reserved for event modules
event.json
Every event has an event.json as its main configuration file.
Minimal
{
"id": "summer",
"name": "Summer Event",
"version": "1.0.0",
"description": "",
"modules": []
}
With world
{
"id": "summer",
"name": "Summer Event",
"version": "1.0.0",
"description": "The big Summer Event 2026",
"world": {
"name": "summer_world",
"environment": "NORMAL",
"generator": null,
"unload_on_stop": true,
"save_on_stop": true,
"fallback_world": "world"
},
"modules": []
}
event.json Reference
General fields
Field Type Required Description
id String Yes Unique event ID — lowercase, a-z , 0-9 , - , _
name String Yes Display name
version String No Event version, default 1.0.0
description String No Short description
modules Array No Reserved for future module system
world block
Field Type Default Description
name String — Name of the world to load
environment String NORMAL NORMAL , NETHER or THE_END
String Custom world generator plugin
Field Type Default Description
generator null
unload_on_stop Boolean true Unload world when event stops
save_on_stop Boolean true Save world before unloading
fallback_world String world World players are teleported to on stop
ID Rules
Event IDs must follow these rules:
Lowercase only
Allowed characters: a-z , 0-9 , - , _
Must start with a letter or digit
Maximum 32 characters
Valid examples
summer
halloween-2026
special_mode
event1
Invalid examples
Summer ← uppercase not allowed
my event ← spaces not allowed
-summer ← must not start with a dash
Multiple Events
You can have as many events as you need:
plugins/
└── Eventum-Core/
└── events/
├── summer/
├── halloween/
•
•
•
•
├── christmas/
└── special-mode/
Each event is fully isolated from the others.