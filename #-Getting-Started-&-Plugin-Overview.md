# Getting Started & Plugin Overview

Welcome to FXItems! This page will help you understand the core ideas and setup process.

## What is FXItems?

FXItems is a framework for Spigot/PaperMC that lets developers create custom items, foods, commands, and event-driven behaviors at a high level of flexibility. It is designed for those who want to build unique gameplay mechanics, mini-games, RPG systems, and more.

## Key Features

- Modular registration for custom items, foods, commands, and events.
- Extensive utility library for common game mechanics (cooldowns, mana, effects, projectiles, teleport).
- Addon API for external plugins to integrate or extend FXItems.
- Sample code and template classes to accelerate your development.

## Requirements

- Spigot or PaperMC server (1.17+ recommended)
- Java 17 or newer
- Coding knowledge in Java

## Installation

1. Place the FXItems jar into your plugins folder.
2. Start/reload your server.
3. (For development) Clone the source or add FXItems as a dependency in your build tool.

## Directory Structure

Key source code directories:
```
com.noctify.Main         (core plugin logic)
com.noctify.Main.Utils   (utility classes)
com.noctify.Custom       (your custom items, foods, commands, events)
com.noctify.API          (public API for addons)
```

---

Continue to [The Registry System: Items, Foods, Commands, Events](The-Registry-System).