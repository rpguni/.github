# RPGUni

**Worldbuilding for tabletop RPGs - your worlds, on your machine.**

RPGUni is a local-first desktop app for building rich fictional worlds and planning tabletop RPG campaigns. Create universes full of interconnected characters, locations, items, factions, and more - then bring them to the table.

Everything lives in a single SQLite database on your computer. No accounts, no cloud, no subscription required to own your own lore.

## What it does

- 🌍 **Universes** - every world is its own self-contained workspace, bound to the game system of your choice (D&D 5E and many others)
- 🧝 **A unified entity system** - characters, locations, items, creatures, deities, factions, and 20+ more types, all sharing one consistent model. Define your own custom types when the built-ins aren't enough
- 📋 **Custom attributes** - add your own categories and fields to any entity type (ability scores, combat stats, whatever your system needs) without waiting on us
- 🔗 **Relationships** - connect anything to anything: family ties, rivalries, memberships, "lives in", "owns". Inverse relationships are created automatically
- 🖼️ **Media library** - attach images to entities and browse everything you've uploaded, organized per universe
- 🏷️ **Tags & notes** - cross-cutting organization plus free-floating idea capture for the thoughts that don't fit anywhere yet

## How it's built

Electron + React + SQLite, with type-safe IPC end to end (TypeScript, tRPC, Drizzle, Zod). Local-first by design: your data is a plain SQLite file with automatic daily backups.

## Status

🚧 RPGUni is in active development and not yet released. The worldbuilding core - universes, entities, attributes, relationships, media, and tagging — is implemented; search and discovery round out the v1 release, with maps, calendars, random tables, and campaign play on the roadmap.

Watch this space. ⭐
