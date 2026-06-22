Commands provided by SocketEnhancements.

## /sea

`/sea` stands for "SocketEnhancements Admin" and is a multipurpose operator-only command primarily for use in debugging/testing. It is a "super command" with the following "sub commands", all of which operate on the item held in the caller's mainhand (they will fail if no item is being held), referred to as "the item".

### /sea bind

`/sea bind {enhancements}` attempts to bind the listed enhancements to the item. A list of all registered enhancements will be sent as tab-complete suggestions. If a binding fails, the next enhancement will be bound, etc.

Example usage: `/sea bind protected explosive` - attempts to bind "Protected" and "Explosive" to the item.

### /sea add

Alias for `/sea addsocket`, see below.

### /sea addsocket

`/sea addsocket {n}` attempts to add `n` sockets to the item. It will not add any sockets if doing so would push the item over its socket limit.

Example usage: `/sea addsocket 2` - attempts to add 2 sockets to the item.

### /sea remove

`/sea remove {enhancement}` attempts to remove `enhancement` from the item. This may be an unregistered enhancement. Meaning it can be used for removing disabled enhancements, etc. If the enhancement is not present on the item (or more specifically, the item's `PersistentDataContainer` does not contain the given string), nothing will happen.

Example usage: `/sea remove protected` - attempts to remove "protected" from the item.

### /sea replace

`/sea replace {enhancement1} {enhancement2}` attempts to replace "enhancement1" with "enhancement2" on the item. Similar to `/sea remove`, the first enhancement may be an unregistered enhancement, so this can be used for updating items after an enhancement's name has been changed, etc.

Example usage: `/sea replace protected explosive` - attempts to replace "protected" with "explosive".

### /sea help

`/sea help` prints help messages for each subcommand.

