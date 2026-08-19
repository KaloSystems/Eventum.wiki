# Eventum

A lightweight, modular event framework for Paper servers and Minecraft networks.

Create, manage, start, and stop isolated events without mixing temporary
event functionality into your main server setup.

---

## 🔗 Navigation

| Page | Description |
|---|---|
| [[Installation]] | Plugin installieren und einrichten |
| [[Getting Started]] | Erstes Event erstellen |
| [[Event Structure]] | Ordnerstruktur und event.json |
| [[Event Lifecycle]] | Status-Übergänge verstanden |
| [[World Management]] | Welten laden und entladen |
| [[Commands]] | Alle Befehle im Überblick |
| [[Permissions]] | Berechtigungen konfigurieren |
| [[Developer API]] | Eventum in eigenen Plugins nutzen |

---

## ✦ Features

- 🧩 **Modular Events** — Event-Funktionalität sauber vom Hauptplugin getrennt
- ▶️ **Runtime Control** — Events jederzeit starten und stoppen
- 📦 **Isolated Structure** — Jedes Event hat sein eigenes Verzeichnis
- ⚙️ **Event Configuration** — Konfiguration über `event.json`
- 🔄 **Lifecycle Management** — `Created → Loaded → Running → Stopped`
- 🌍 **World Management** — Welten automatisch laden und entladen
- 🔐 **Permissions** — Eingebaute Berechtigungen für Admins
- 💬 **Smart Commands** — Einfache Befehle mit Tab-Completion
- 🌐 **Network Ready** — Für Minecraft-Netzwerke konzipiert
- 🪶 **Lightweight** — Minimaler Overhead, Fokus auf Einfachheit
- 🧑‍💻 **Developer API** — Eigene Eventum-Komponenten entwickeln

---

## 📋 Requirements

| Requirement | Value |
|---|---|
| Server software | Paper |
| Minecraft | 1.21+ |
| Java | 21+ |

---

## ⚡ Quick Start

**1. Plugin installieren**

JAR in den `plugins/`-Ordner legen und Server starten.

**2. Erstes Event erstellen**

