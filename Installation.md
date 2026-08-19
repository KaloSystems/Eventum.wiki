# Installation

This page explains how to install Eventum on your Paper server or network.

---

## 📋 Requirements

| Requirement | Value |
|---|---|
| Server software | Paper |
| Minecraft | 1.21+ |
| Java | 21+ |

> Eventum does **not** work on Spigot, CraftBukkit or forks that are not
> based on Paper.

---

## 📥 Download

Download the latest release from the
[Releases page](https://github.com/fruitonia/Eventum/releases).

The file you need is:


---

## ⚙️ Setup

**1. Stop your server**

Always stop your server before adding new plugins.

**2. Copy the JAR**

Place `Eventum-Core-x.x.x.jar` into your server's `plugins/` folder:


**3. Start your server**

Start your server. Eventum will generate its default folder structure
automatically:


**4. Verify installation**

Run the following command in-game or in the console:


If Eventum is installed correctly, you will see:


---

## 🗂 Generated File Structure

After the first start, Eventum creates the following structure:

Every event you create will get its own subdirectory inside `events/`:


---

## 🔧 Configuration

The global `config.yml` is generated automatically on first start:

```yaml
# Eventum configuration

# Default fallback world for events without their own fallback_world setting.
default-fallback-world: "world"
