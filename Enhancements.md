# Enhancements

Enhancements are the foundation of SocketEnhancements, even sockets themselves are (internally) enhancements.

Enhancements are added to items either with the `/sea bind` command or with Enhancement Tables.

## Enhancement Tables

Enhancement tables, if enabled. Are a feature allowing enhancements to be added to items through enchanting tables, Simply place an item with an empty socket in an enhancement table and press one of the enchant buttons. An enhancement of that rarity will be randomly chosen and applied to the item.

## Enhancements list

<!-- Note: add what items each enhancement can be bound to. -->

### Protected

Protected is the OG enhancement, being the first to be implemented in both versions of the plugin. It is also very simple: It will protected enhanced items from breaking, but will be removed from the item in the process.

### Blink

Blink, inspired by the teleportation ability in Dishonored. Allows players to teleport to the block they are looking at. (Or somewhere nearby, if that location is considered 'unsafe')

It is activated by 'use'ing (default right-click) the item, and will deduct a configurable amount of either an item (held in offhand) or experience points on use. If the cost isn't met, nothing will happen.

### Boost

Boost was born from the frustration of constantly running out of fireworks will flying in an elytra, on use (same as blink) while gliding, it boosts the player with a configurable rocket, damaging the item and possibly the player (also configurable).

### Cushioning

Tired of dying from "kinetic energy"? This is the enhancement for you!

On colliding with a wall while flying with an elytra, this will reduce damage taken by a configurable amount.



***

This page is incomplete, see the enhancements configuration file (`/SocketEnhancements/src/main/resources/enhancements.yml`) for more info.
