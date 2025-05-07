Sockets are 'slots' in items which Enhancements can be *bound* to. Sockets can be added to items with `/sea addsocket` or Orbs of Binding.

Every item has a "socket limit", the maximum amount of sockets which can be added to it. Socket limits are the main limiter to how powerful items can become when using SocketEnhancements. If an item doesn't have a socket limit specified for it, the `default` is used.

## Configuration

| Field                | Default                             |
| -------------------- | ----------------------------------- |
| empty_socket_message | <white><italic:false><Empty Socket> |
| default              | 0                                   |
| limits               | Set socket limits, see below.       |

### Socket limits

| Item (Material)      | Default |
| -------------------- | ------- |
| BOW                  | 5       |
| CHAINMAIL_BOOTS      | 3       |
| CHAINMAIL_CHESTPLATE | 3       |
| CHAINMAIL_HELMET     | 3       |
| CHAINMAIL_LEGGINGS   | 3       |
| CROSSBOW             | 6       |
| DIAMOND_AXE          | 5       |
| DIAMOND_BOOTS        | 5       |
| DIAMOND_CHESTPLATE   | 5       |
| DIAMOND_HELMET       | 5       |
| DIAMOND_HOE          | 5       |
| DIAMOND_LEGGINGS     | 5       |
| DIAMOND_PICKAXE      | 5       |
| DIAMOND_SHOVEL       | 5       |
| DIAMOND_SWORD        | 5       |
| ELYTRA               | 2       |
| FISHING_ROD          | 2       |
| FLINT_AND_STEEL      | 2       |
| GOLDEN_AXE           | 6       |
| GOLDEN_BOOTS         | 6       |
| GOLDEN_CHESTPLATE    | 6       |
| GOLDEN_HELMET        | 6       |
| GOLDEN_HOE           | 6       |
| GOLDEN_LEGGINGS      | 6       |
| GOLDEN_PICKAXE       | 6       |
| GOLDEN_SHOVEL        | 6       |
| GOLDEN_SWORD         | 6       |
| IRON_AXE             | 3       |
| IRON_BOOTS           | 3       |
| IRON_CHESTPLATE      | 3       |
| IRON_HELMET          | 3       |
| IRON_HOE             | 3       |
| IRON_LEGGINGS        | 3       |
| IRON_PICKAXE         | 3       |
| IRON_SHOVEL          | 3       |
| IRON_SWORD           | 3       |
| LEATHER_BOOTS        | 2       |
| LEATHER_CHESTPLATE   | 2       |
| LEATHER_HELMET       | 2       |
| LEATHER_LEGGINGS     | 2       |
| NETHERITE_AXE        | 6       |
| NETHERITE_BOOTS      | 6       |
| NETHERITE_CHESTPLATE | 6       |
| NETHERITE_HELMET     | 6       |
| NETHERITE_HOE        | 6       |
| NETHERITE_LEGGINGS   | 6       |
| NETHERITE_PICKAXE    | 6       |
| NETHERITE_SHOVEL     | 6       |
| NETHERITE_SWORD      | 6       |
| SHIELD               | 4       |
| TRIDENT              | 4       |
| TURTLE_HELMET        | 3       |

## Orbs of Binding

Orbs of Binding are the primary method of adding sockets to items. Once crafted, place an item in a crafting table and add the desired number of orbs, if adding that many orbs would push the item over its socket limit, they won't be applied.

Whether orbs can be obtained, their item type, the ingredients used to craft them, and whether they can be destroyed in fire/lava are configurable.

### Configuration

| Field       | Default                                              |
| ----------- | ---------------------------------------------------- |
| enabled     | true                                                 |
| material    | "CONDUIT"                                            |
| ingredients | ["BLAZE_POWDER", "PRISMARINE_SHARD", "CHORUS_FRUIT"] |
| flammable   | false                                                |