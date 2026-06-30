This page details how to create custom Enhancements and register them with SocketEnhancements.

## Load services

To create and register an Enhancement, you will need to add SocketEnhancements as a dependency and load the `EnhancementManager` and `EnhancedItemForge` services.

```
private EnhancementManager enhancementManager;
private EnhancedItemForge enhancedItemForge;

public void onEnable() {
    PluginManager pluginManager = getServer().getPluginManager();
    if (pluginManager.getPlugin("SocketEnhancements") == null) {
        getLogger().severe("SocketEnhancements isn't loaded.");
        pluginManager.disablePlugin(this);
    }

    this.enhancementManager = getServer().getServicesManager()
        .load(EnhancementManager.class);

    if (this.enhancementManager == null) {
        getLogger().severe("Failed to get EnhancementManager service.");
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

## Create the Enhancement

To create the Enhancement itself, you will need to create a class that implements either `ActiveEnhancement` or `PassiveEnhancement`.

You will also need to import `EnhancementRarity`, `EnhancedItemForge`, and `EnhancedItemForge.EnhancedItem`.

### The Enhancement interface

The `Enhancement` interface contains the core fields required by any Enhancement but should not be implemented directly in most cases. Its fields are as follows:

| Member signature (All `public`)          | Explanation                                                                |
| ---------------------------------------- | -------------------------------------------------------------------------- |
| `String name()`                          | The unique identifier of this enhancement, ideally in `lower_snake_case`.  |
| `TextComponent socketMessage()`          | The Lore message displayed on items with this enhancement.                 |
| `EnhancementRarity rarity()`             | The rarity of the Enhancement, see below.                                  |
| `boolean isValidItem(EnhancedItem item)` | Whether this Enhancement can be bound to `item`.                           |

The socketMessage is a TextComponent (styled text). The `MiniMessage` interface is recommended for creating this.

`EnhancementRarity` is an enum with four fields: `I`, `II`, `III` and `IMPOSSIBLE`. These represent how hard-to-get the Enhancement is, with `IMPOSSIBLE` meaning it will be ignored by most Enhancement-adding facilities such as "Enhancement Tables".

A good way to find out whether an item is of a particular 'type' is to use the PaperMC `BaseTag` enum. See examples below.

### ActiveEnhancement

An `ActiveEnhancement` is an Enhancement that is activated on a specific Event such as a player taking damage. It extends both Enhancement and Listener.

This example creates an Enhancement that is activated on attacking another entity. It has a 50% chance (using the 'Dice' helper) to summon lightning at the defender's position.

It will be limited to swords, spears and axes by checking whether the item passed to `isValidItem()` has any of the `ITEMS_SWORDS`, `ITEMS_SPEARS` OR `ITEMS_AXES` tags.

```
public class SmiteyEnhancement implements ActiveEnhancement {
    private static final TextComponent socketMessage = (TextComponent)
        MiniMessage.miniMessage()
        .deserialize("<!italic><gold><<rainbow>Smitey!<gold>>");

    private final EnhancedItemForge forge;

    /**
     * Create a SmiteyEnhancement.
     *
     * @param forge The current EnhancedItemForge.
     */
    public SmiteyEnhancement(EnhancedItemForge forge) {
        this.forge = forge;
    }

    @EventHandler(ignoreCancelled=true)
    public void run(EntityDamageByEntityEvent context) {
        if (context.getDamager() instanceof LivingEntity attacker) {
            if (context.getEntity() instanceof LivingEntity defender) {
                ItemStack weapon = attacker.getEquipment().getItemInMainHand();
                if (weapon.isEmpty() || !forge.has(weapon, this))
                    return;

                if (roll(0.5))
                    defender.getWorld().strikeLightning(defender.getLocation());
            }
        }
    }

    public String name() {
        return "smitey";
    }

    public TextComponent socketMessage() {
        return socketMessage;
    }

    public EnhancementRarity rarity() {
        return EnhancementRarity.II;
    }

    public boolean isValidItem(EnhancedItem item) {
        return ITEMS_SWORDS.isTagged(item.itemStack().getType())
            || ITEMS_SPEARS.isTagged(item.itemStack().getType())
            || ITEMS_AXES.isTagged(item.itemStack().getType());
    }
}
```

### PassiveEnhancement

A `PassiveEnhancement` is an Enhancement run on a timer - say, every 5 seconds. The interface provides the `getPlayers()` default method - this returns a Collection of all currently online players.

It requires a method with the signature `public long period()`. This returns the delay, in *ticks*, between the `run()` method being called.

The following (abbreviated) example runs every 10 seconds and applies levitation to any players wearing a helmet with the Enhancement.

```
public class BalloonEnhancement implements PassiveEnhancement {
    private static final PotionEffect levitationEffect = new PotionEffect(
        PotionEffectType.LEVITATION, 10, 1, false, false, false);

    private final EnhancedItemForge forge;

    public void run() {
        for (Player player : getPlayers()) {
            ItemStack helmet = player.getInventory().getHelmet();
            if (helmet == null || helmet.isEmpty())
                return;

            if (forge.has(helmet, this))
                player.addPotionEffect(levitationEffect);
        }
    }

    public long period() {
        return 200;
    }
}
```

## Register and test your Enhancement

Registering an Enhancement simply requires calling the `EnhancementManager.register()` method with an instantiation of the class.

```
enhancementManager.register(new SmiteyEnhancement(enhancedItemForge));
enhancementManager.register(new BalloonEnhancement(enhancedItemForge));
```

Job done, the custom Enhancement is fully functioning and will be treated identically to any core SocketEnhancements enhancement.
