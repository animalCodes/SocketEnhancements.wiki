The ItemEventBlocker class provides an interface for easily preventing custom items from being used in certain ways.

For example, it is used to prevent Enhancement Gems (which by default are end crystals) from being placed.

## Usage

To prevent usage of an item, you must construct an ItemEventBlocker for it, providing the current JavaPlugin as it is required for registering the event handler(s), an 'itemChecker' predicate for identifying the custom item in question, an optional event priority to use for all the 'blockers', and finally a list of actions to be blocked.

The available itemEventBlocker constructors as of version 1.2.0 are as follows, if the EventPriority is skipped, `LOWEST` is used by default.
```
public ItemEventBlocker(JavaPlugin plugin, Predicate<ItemStack> itemChecker, BlockableAction ...actions)

public ItemEventBlocker(JavaPlugin plugin, Predicate<ItemStack> itemChecker, EventPriority priority, BlockableAction ...actions)
```

### itemChecker

The itemChecker is passed an ItemStack and must return `true` if the 'action' (event) should be blocked.

No restrictions are placed on the Predicate aside from this. Although, it is recommended to use a unique PersistentDataContainer for identifying custom items, as this allows old custom items to still be used if, say, the Material is changed. (This is the method used for all SocketEnhancements custom items such as Orbs of Binding)

### BlockableAction

BlockableAction is an enum listing various 'actions' (such as the item being placed, shot from a bow, smelt in a furnace, etc. etc.) that can be blocked. It also provides a `canX()` (i.e. `canUseInRecipe()`) method for each action, which takes a Material and returns a boolean representing whether that action can be performed with an item of that type.

The exact list will continue to expand as new features are added to Minecraft, so rather that explicitly listing out every action you intend to be blocked, it is highly recommended to use the `getValidActions(Material)` static method. This returns a list of ALL actions that can be performed with the given Material.

Note that the default EventPriority of LOWEST generally means that an item can be stopped from being used in a standard recipe, but still be used in a custom one.

## Example

The following shortened example prevents any item with lore from being used as fuel in a furnace, smoker, etc.

```
private ItemEventBlocker fuelBlocker;

public void onEnable() {
    this.fuelBlocker = new ItemEventBlocker(this, item -> {
        return item.hasItemMeta() && item.getItemMeta().hasLore();
    }, BlockableAction.BURN);
}
```