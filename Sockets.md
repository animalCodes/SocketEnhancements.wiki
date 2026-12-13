Sockets are 'slots' in items which Enhancements can be *bound* to. Sockets can be added to items with `/sea addsocket` or Orbs of Binding.

Every item has a "socket limit", the maximum amount of sockets which can be added to it. Socket limits are the main limiter to how powerful items can become when using SocketEnhancements. If an item doesn't have a socket limit specified for it, the `default` is used.

## Configuration

`empty_socket_message` uses [MiniMessage](https://docs.papermc.io/adventure/minimessage/format/#minimessage-format) format.

| Field                | Default                                  |
| -------------------- | ---------------------------------------- |
| empty_socket_message | <white><italic:false><Empty Socket>      |
| default              | 0                                        |
| limits               | Per-item socket limits, see below.       |

### Socket limits

| Item (Material)      | Default |
| -------------------- | ------- |
| BOW                  | 4       |
| CHAINMAIL_BOOTS      | 2       |
| CHAINMAIL_CHESTPLATE | 2       |
| CHAINMAIL_HELMET     | 2       |
| CHAINMAIL_LEGGINGS   | 2       |
| COPPER_AXE           | 2       |
| COPPER_BOOTS         | 2       |
| COPPER_CHESTPLATE    | 2       |
| COPPER_HELMET        | 2       |
| COPPER_HOE           | 2       |
| COPPER-LEGGINGS      | 2       |
| COPPER_PICKAXE       | 2       |
| COPPER_SHOVEL        | 2       |
| COPPER_SPEAR         | 2       |
| COPPER_SWORD         | 2       |
| CROSSBOW             | 3       |
| DIAMOND_AXE          | 4       |
| DIAMOND_BOOTS        | 4       |
| DIAMOND_CHESTPLATE   | 4       |
| DIAMOND_HELMET       | 4       |
| DIAMOND_HOE          | 4       |
| DIAMOND_LEGGINGS     | 4       |
| DIAMOND_PICKAXE      | 4       |
| DIAMOND_SHOVEL       | 4       |
| DIAMOND_SPEAR        | 4       |
| DIAMOND_SWORD        | 4       |
| ELYTRA               | 2       |
| FISHING_ROD          | 2       |
| FLINT_AND_STEEL      | 2       |
| GOLDEN_AXE           | 5       |
| GOLDEN_BOOTS         | 5       |
| GOLDEN_CHESTPLATE    | 5       |
| GOLDEN_HELMET        | 5       |
| GOLDEN_HOE           | 5       |
| GOLDEN_LEGGINGS      | 5       |
| GOLDEN_PICKAXE       | 5       |
| GOLDEN_SHOVEL        | 5       |
| GOLDEN_SPEAR         | 5       |
| GOLDEN_SWORD         | 5       |
| IRON_AXE             | 3       |
| IRON_BOOTS           | 3       |
| IRON_CHESTPLATE      | 3       |
| IRON_HELMET          | 3       |
| IRON_HOE             | 3       |
| IRON_LEGGINGS        | 3       |
| IRON_PICKAXE         | 3       |
| IRON_SHOVEL          | 3       |
| IRON_SPEAR           | 3       |
| IRON_SWORD           | 3       |
| LEATHER_BOOTS        | 2       |
| LEATHER_CHESTPLATE   | 2       |
| LEATHER_HELMET       | 2       |
| LEATHER_LEGGINGS     | 2       |
| MACE                 | 3       |
| NETHERITE_AXE        | 5       |
| NETHERITE_BOOTS      | 5       |
| NETHERITE_CHESTPLATE | 5       |
| NETHERITE_HELMET     | 5       |
| NETHERITE_HOE        | 5       |
| NETHERITE_LEGGINGS   | 5       |
| NETHERITE_PICKAXE    | 5       |
| NETHERITE_SHOVEL     | 5       |
| NETHERITE_SPEAR      | 5       |
| NETHERITE_SWORD      | 5       |
| SHIELD               | 4       |
| TRIDENT              | 3       |
| TURTLE_HELMET        | 3       |

## Orbs of Binding

Orbs of Binding are the primary method of adding sockets to items. Once crafted, place an item in a crafting table and add the desired number of orbs. By default, if adding that many orbs would push the item over its socket limit, they won't be applied. (Assuming the item has a socket limit of at least 1) But this can be changed by increasing the `bonus_sockets` field.

Whether orbs can be obtained, their item type, the ingredients used to craft them, and whether they can be destroyed in fire/lava are configurable.

### Configuration

`craftable` defines whether orbs can be crafted. Setting this to "false" while keeping orbs `enabled` will allow previously-obtained orbs to be used, while preventing player's from crafting new ones.

`bonus_sockets` allows orbs to add sockets over an item's set socket limit by the stated amount.

| Field         | Default                                              |
| ------------- | ---------------------------------------------------- |
| enabled       | true                                                 |
| craftable     | true                                                 |
| bonus_sockets | 0                                                    |
| material      | "CONDUIT"                                            |
| ingredients   | ["BLAZE_POWDER", "PRISMARINE_SHARD", "CHORUS_FRUIT"] |
| flammable   | false                                                |