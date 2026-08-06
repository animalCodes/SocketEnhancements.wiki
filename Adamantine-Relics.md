Adamantine Relics are special items that can be used to make items unbreakable. They require one Bedrock Fragment, one Void Essence, and one Charged Membrane. Obtained as follows.

They can only be enabled if the Surpassing and Rebound enhancements are also enabled.

## Bedrock Fragments

Bedrock fragments, if enabled, have a chance to drop when a bedrock block is broken using the Surpassing enhancement.

They cannot be destroyed in fire or lava.

## Void Essence

Void essence, if enabled, may be given to the player when they 'rebound' off of the void using the Rebound enhancement.

## Charged Membrane

Charged membrane has a chance to drop when a Phantom is damaged by lightning.

They cannot be destroyed in fire or lava.

## Adamantine Relics

Once the above items have been obtained, they can be combined in a crafting interface to create an Adamantine Relic. This can then be added to an item in a smithing table to make it unbreakable. Said item must not have the Protected enhancement or already be unbreakable.

### Configuration (in enhancements.yml)

If you don't want players to be able to craft Adamantine Relics, but still want any that already exist to be usable, set `enabled` to `true` and `craftable` to `false`.

| Field                | Default     |
| -------------------- | ----------- |
| enabled              | true        |
| craftable            | true        |
| material             | NETHER_STAR |
| membrane_drop_chance | 0.8         |