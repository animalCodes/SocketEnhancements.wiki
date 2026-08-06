Enhancements are the foundation of SocketEnhancements, even sockets are internally represented as enhancements.

Enhancements are added to items either with the `/sea bind` command or with Enhancement Tables.

## Enhancement Tables

Enhancement tables, if enabled. Are a feature allowing enhancements to be added to items through enchanting tables, Simply place an item with an empty socket in an enhancement table and press one of the enchant buttons. An enhancement of that rarity (or lower, see below) will be randomly chosen and applied to the item.

### Configuration

the `cost_x` fields dictate how many experience levels the enhancer must have for each button. (`cost_one` is for the first button, etc)

The `additive_pools` field controls the contents of the "pools" from which enhancements are drawn.

When a user enhances an item in an enchanting table, an enhancement is randomly chosen from a selection of valid enhancements, themselves drawn from the pool corresponding to the button they pressed. (I-III). If `additive_pools` is true, those pools will contain enhancements of that rarity AND any enhancements of lesser rarities, so pool 'III' will also contain enhancements of rarities I and II. Otherwise, the pools will only contain enhancements of that exact rarity.


| Field          | Default |
| -------------- | ------- |
| enabled        | true    |
| cost_one       | 8       |
| cost_two       | 16      |
| cost_three     | 32      |
| additive_pools | true    |

## Enhancement Gems

Enhancement gems are enhancements in item form, allowing enhancements to be removed, stored, and re-added to items.

They are obtained by holding an enhanced item in your mainhand, crouching, and *interacting* with a grindstone.

### Configuration

If enhancement gems are disabled, (`enabled` set to `false`), any previously-obtained gems will no longer be treated as special items, so players' will be able to place, smelt, etc. them.

`obtainable` is a separate flag indicating whether gems can be obtained in the first place. If you wish to disable gems but think players already have some, it is recommended that you set `enabled` to true and `obtainable` to false. This way players will still be able to use previously-obtained gems.

`block` is the Bukkit Material block type that must be interacted with. `material` is the type of item Enhancement Gems will be. Neither can be AIR.

| Field      | Default       |
| ---------- | ------------- |
| enabled    | true          |
| obtainable | true          |
| block      | "GRINDSTONE"  |
| material   | "END_CRYSTAL" |
| flammable  | false         |

## Enhancements list

Each Enhancement has configuration options, detailed below. The text contained in ()s after the Enhancement name is what items the Enhancement can be bound to.

Many Enhancements have percentage values, these are expressed as decimals such that "0.5" means 50%, and so on.

### Protected
(Anything damageable except elytras)

Protected is the OG Enhancement, being the first to be implemented in both versions of the plugin.

On an item reaching 0 durability, restore it to full durability and remove enhancement.

#### Configuration

| Field     | Default       |
| --------- | ------------- |
| enabled   | true          |

### Blink
(Any item without Boost that is neither an elytra nor considered an armour piece)

Blink, inspired by the teleportation ability in Dishonored. Allows players to teleport to the block they are looking at.

On interacting with the air while crouching, not having blindness, meeting the cost, (see below) and holding an enhanced item in mainhand, teleport to looked at block. Or somewhere nearby if that location is considered 'unsafe'.

If the player aims at a wall, the Enhancement will either teleport them to the foot of that wall, or to it's peak (whichever is closest).

If no 'safe' location can be found, the teleport fails and no cost is deducted.

#### Configuration

The `cost_type` can be a Bukkit Material, in which case at least that many items of that type must be held in the user's offhand. Or any other string. In this case, the player must have at least `cost_amount` experience points.

Provided the cost is met, the items / points will be deducted when the effect is activated.

`max_distance` is the maximum number of blocks that can be traversed, although the actual distance travelled may vary due to the Enhancement trying to find a "safe" location.

| Field        | Default |
| ------------ | ------- |
| enabled      | true    |
| cost_type    | "EXP"   |
| cost_amount  | 16      |
| max_distance | 64      |

### Boost
(Any damageable, non-amour or elytra item without Blink)

On "using" an enhanced item while gliding, 'boost' the player, damaging the item. There is a chance that the boost will damage the player.

#### Configuration

`cost` is the number of experience points to deduct on use, duration is the firework 'duration' - higher numbers mean a bigger boost.

| Field         | Default |
| ------------- | ------- |
| enabled       | true    |
| cost          | 8       |
| duration      | 2       |
| damage_chance | 0.15    |

### Cushioning
(Any helmet)

On colliding with a wall while flying with an elytra, reduce damage taken by a certain percentage and give player a certain amount of experience points depending on how much damage was avoided.

#### Configuration

`damage_taken` is a multiplier for how much damage is avoided - 0.5 means take half damage, etc.

`exp_gain` decides how much of the avoided damage should be given to the player as experience points - "1" means receive the same number as points (rounded down), 2 means double, etc.

| Field        | Default |
| ------------ | ------- |
| enabled      | true    |
| damage_taken | 0.5     |
| exp_gain     | 1       |

### Directing
(Any helmet)

On being struck with lightning, increase food level, saturation, and apply various potion effects to the player.

#### Configuration

`effects` is a list of PotionEffects, each may have the following fields:
- effect (Namespaced key of effect)
- duration (Duration of effect in ticks)
- amplifier (Potion strength)
- ambient (Whether the effect is 'ambient')
- has-particles (Whether the effect has particles)
- has-icon (Whether the effect has an icon)

| Field           | Default                            |
| --------------- | ---------------------------------- |
| enabled         | true                               |
| food_gain       | 4                                  |
| saturation_gain | 9.6                                |
| effects         | List of potion effects, see below. |

Effect 1:

| Field     | Default                |
| --------- | ---------------------- |
| effect    | "minecraft:absorption" |
| duration  | 2400                   |
| amplifier | 1                      |

Effect 2:

| Field     | Default                  |
| --------- | ------------------------ |
| effect    | "minecraft:regeneration" |
| duration  | 100                      |
| amplifier | 2                        |

Effect 3:

| Field     | Default                     |
| --------- | --------------------------- |
| effect    | "minecraft:fire_resistance" |
| duration  | 200                         |
| amplifier | 1                           |

### Explosive
(Any pickaxe without Capturing)

On breaking a block also break all blocks within a 1-block radius. (3*3 cube centered on mined block).

This should work with most region protection plugins (will not break 'claimed' blocks).

Possibly costs a given item held in the player's offhand or experience points.

#### Configuration

`cost_type` is either a Bukkit Material key, in which case at least `cost_amount` of that item must be held in the player's offhand on use. Otherwise, `cost_amount` experience points will be taken on use.

| Field       | Default     |
| ----------- | ----------- |
| enabled     | true        |
| cost_type   | "GUNPOWDER" |
| cost_amount | 2           |

### Capturing
(Any pickaxe without Explosive)

Allows mob spawners to be collected, may be consumed on use.

#### Configuration

| Field      | Default |
| ---------- | ------- |
| enabled    | true    |
| single_use | false   |

### Scorching
(Any armour piece)

On being attacked by an entity, has a chance to knock back attacker and set them on fire. Chance of activation increases per Enhanced armour piece.

#### Configuration

| Field      | Default |
| ---------- | ------- |
| enabled    | true    |
| chance_per | 0.2     |
| fire_ticks | 40      |
| knockback  | 0.5     |

### Lifesteal
(Any sword, axe or spear)

On attacking another entity, have a chance to gain some of the damage dealt as health.

#### Configuration

| Field   | Default |
| ------- | ------- |
| enabled | true    |
| chance  | 0.5     |
| gain    | 0.25    |

### Withering
(Any sword, axe or spear)

On attacking another entity, have a chance to apply wither to victim.

#### Configuration

`duration` and `amplifier` dictate the duration (in ticks) and strength of the Wither effect, respectively.

| Field     | Default |
| --------- | ------- |
| enabled   | true    |
| chance    | 0.3     |
| duration  | 160     |
| amplifier | 1       |

### Undying
(Any sword, axe, or shield)

When held (in mainhand or offhand) on taking fatal damage, prevent death and apply potion effects.

#### Configuration

See Directing section for explanation of PotionEffect fields.

| Field           | Default                            |
| --------------- | ---------------------------------- |
| enabled         | true                               |
| effects         | List of potion effects, see below. |

Effect 1:

| Field     | Default                  |
| --------- | ------------------------ |
| effect    | "minecraft:regeneration" |
| duration  | 400                      |
| amplifier | 2                        |

Effect 2:

| Field     | Default                     |
| --------- | --------------------------- |
| effect    | "minecraft:fire_resistance" |
| duration  | 400                         |
| amplifier | 1                           |

Effect 3:

| Field     | Default                |
| --------- | ---------------------- |
| effect    | "minecraft:absorption" |
| duration  | 100                    |
| amplifier | 1                      |

### Harvesting
(Any hoe)

On interacting with a 'crop' (any "ageable" block aside from chorus flowers), harvest and replant that crop. Potentially costs experience points.

Due to the fiddlyness of modifying block drops, this technically gives the user one more crop item than if they harvested it manually, as the replaced block is not deducted from the drops.

#### Configuration

| Field       | Default      |
| ----------- | ------------ |
| enabled     | true         |
| cost_amount | 1            |

### Rebound
(Boots)

On taking void or lava damage, boost wearer via a Wind Charge explosion and cancel damage. Costs experience points.

#### Configuration

| Field       | Default   |
| ----------- | --------- |
| enabled     | true      |
| cost_amount | 8         |
| essence     | See below |

Rebound can be a source of "Void Essence", used in crafting Adamantine Relics. Configuration is as follows.

| Field       | Default    |
| ----------- | ---------- |
| enabled     | true       |
| material    | SCULK_VEIN |
| drop_chance | 0.2        |

### Surpassing
(Any pickaxe without Capturing)

Allows Bedrock to be broken. Costs experience points, damages pickaxe, and may be consumed on use.

#### Configuration

| Field           | Default   |
| --------------- | --------- |
| enabled         | true      |
| single_use      | true      |
| experience_cost | 32        |
| damage_cost     | 12        |
| fragments       | See below |

If enabled, Surpassing may drop "Bedrock Fragments" when bedrock is broken, these are used in crafting Adamantine Relics.

| Field       | Default    |
| ----------- | ---------- |
| enabled     | true       |
| material    | ECHO_SHARD |
| drop_chance | 0.6        |

### Grapple
(Fishing rods)

Allows fishing rods to be used as grappling hooks - on reeling the hook in when it isn't attached to an entity, launch user (roughly) towards the hook.

#### Configuration

`cost_amount` is how much rod is damaged by on use.

| Field           | Default |
| --------------- | ------- |
| enabled         | true    |
| cost_amount     | 2       |

### Beheading
(Axes)

On killing another player, have a chance to drop their head.

#### Configuration

| Field   | Default |
| ------- | ------- |
| enabled | true    |
| chance  | 0.4     |

### Soulbound
(Any item with a socket limit)

Retains enhanced items on death.

Note that this enhancement is **not** enabled by default. This is due to conflicting with a "grave" plugin used on WanderMC.

#### Configuration

| Field       | Default |
| ----------- | ------- |
| enabled     | false   |
| single_use  | false   |

### Glowing
(Helmets)

Gives wearers night vision while worn.

| Field       | Default |
| ----------- | ------- |
| enabled     | true    |

### Gain
(Any armour)

For each enhanced armour piece, slowly gain experience points.

#### Configuration

Every `delay` seconds, this enhancement will, for each enhanced armour piece worn by a player, try to give them `points` experience points. Assuming the `chance` roll succeeds.

| Field   | Default |
| ------- | ------- |
| enabled | true    |
| delay   | 8       |
| chance  | 0.15    |
| points  | 4       |

## Deleted Enhancements

The following Enhancements are no longer a part of SocketEnhancements.

### Frigid
(Any armour piece without Scorching)

On being attacked, have a chance to freeze and apply mining fatigue to attacker.

#### Configuration

| Field      | Default |
| ---------- | ------- |
| enabled    | true    |
| chance_per | 0.15    |
| duration   | 70      |
| amplifier  | 2       |
