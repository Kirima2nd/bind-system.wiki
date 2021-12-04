This is the enum list of the Bind type that you can use.

## BIND_TYPE_NONE (ID: 0)
This type is unused, because there is no type and when using `Bind_Execute` it does nothing.

## BIND_TYPE_COMMAND (ID: 2)
This type is commonly used for auto executed command, great for some `roleplay` servers.

## BIND_TYPE_CHAT (ID: 2)
This type will execute the action you put and try to call `OnPlayerText`, you may have some custom script inside the callback like: `Player says: Something`. And it's actually good for making some message by pressing some commands without required to type long.

## BIND_TYPE_CUSTOM (ID: 3)
This type is used for making custom action type, for example you want to combine chat with command, or command with kick or anything. If you want to make your own action then you might want to use this.