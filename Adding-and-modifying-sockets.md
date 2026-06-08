This page provides examples for accessing and modifying sockets stored on items using the EnhancedItemForge API.

## Setting up the service

To modify the sockets on items, you will need to add SocketEnhancements as a dependency and load the `EnhancedItemForge` service.

```
private EnhancedItemForge enhancedItemForge;

public void onEnable() {
    PluginManager pluginManager = getServer().getPluginManager();
    if (pluginManager.getPlugin("SocketEnhancements") == null) {
        getLogger().severe("SocketEnhancements isn't loaded.");
        pluginManager.disablePlugin(this);
    }

    this.enhancedItemForge = getServer().getServicesManager()
        .load(EnhancedItemForge.class);

    if (this.enhancedItemForge == null) {
        getLogger().severe("Failed to get EnhancedItemForge service.");
        pluginManager.disablePlugin(this);
    }
}
```

## Accessing SocketEnhancements data on an item

All SocketEnhancements data on items is accessed by creating an `EnhancedItemForge.EnhancedItem` for the given item. This is done with `EnhancedItemForge.create()`.

The following example takes an ItemStack and logs how many sockets it has, its socket limit, and whether it has the "Protected" enhancement.

```
public void logSEData(ItemStack item) {
    EnhancedItem enhancedItem = enhancedItemForge.create(item);

    getLogger().info("Number of sockets: " + enhancedItem.sockets());

    getLogger().info("Socket limit: " + enhancedItem.socketLimit());

    getLogger().info("Is protected? " + enhancedItem.has("protected"));
}

```

It should be noted that `EnhancedItemForge.create()` does not accept 'empty' `ItemStack`s (such as air) - this will cause an exception.

## Adding sockets to items

Adding sockets to `EnhancedItem`s is done via the `addSocket()` method. This will **not** check whether doing so would push the item over its socket limit. This is deliberate - some methods of adding sockets may wish to bypass the limit. (Orbs of binding have a configuration option for adding 'bonus' sockets, for example).

The following example takes an EnhancedItem and adds 1 socket if doing so would *not* push the item over its limit.

Note the call to `EnhancedItem.update()`, this MUST be called for any changes to be applied.

```
public void addSocket(EnhancedItem item) {
    if (item.sockets() + 1 <= item.socketLimit()) {
        item.addSockets(1);
        item.update();
    }
}
```

## Binding enhancements to items

'Binding' enhancements to items is done via `EnhancedItem.bind()` or `EnhancedItem.checklessBind()`, each of which has two variants: one taking a literal Enhancement, the other taking the unique *name* of an enhancement.

`checklessBind()` allows you to bind an Enhancement to an item even if `Enhancement.isValidItem(item)` would return `false` and the item already has the Enhancement. It is intended for niche use / testing, in all other cases `bind()` should be used.

Either variant requires the item to have an empty socket. If any of the checks fail the method will return `false` and no changes will be made.

This example attempts to bind "protected" to the given `EnhancedItem`, and logs a warning if unable to do so.

```
public void bindProtected(EnhancedItem item) {
    if (item.bind("protected")) {
        item.update();
    } else {
        getLogger().warning("Unable to bind \"protected\" to given item.");
    }
}
```

## Removing Enhancements from items

Finally, Enhancements can also be *removed* from items, this is generally used for 'single-use' Enhancements (such as the ubiquitous "protected"). But can also be used for getting rid of deprecated Enhancements, as the method will not check whether the given string is the name of a registered Enhancement, instead simply removing that string from the item's `PersistentDataContainer`.

It is safe to run the method with invalid names - if the string cannot be found, no change will be made.

This example attempts to remove the given Enhancement name from the item, logging whether it was successful.

```
public void removeNamed(EnhancedItem item, String enhancementName) {
    if (item.remove(enhancementName)) {
        getLogger().info("Enhancement \"" + enhancementName + "\" removed.");
        item.update();
    } else {
        getLogger().info("No Enhancement removed.");
    }
}
```
