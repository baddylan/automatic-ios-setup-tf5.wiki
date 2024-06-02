# The No-Idle script.

I have included a No-Idle script for use with TinyFugue 5, which will allow it to help prevent timing out while actually idle.  
However, this script will not work without additional configuration to give it the command it needs to work on the MUCK itself.  

> [!CAUTION]
> Do not use on a MUCK that does not allow anti-idlers/no-idlers/idlers (The name seems to vary from person to person)!!! I am not responsible for the consequences if you decide to do this anyway. Always make sure to check and follow the rules of the MUCK that you're on.

***

### Setup

This is an example using Tapestries MUCK, so adjust as needed for the MUCK you're using it on. An example for more frequently used commands on a MUCK can be found below this.

On the MUCK, create an action called 'ni'  on your own character. To do so, run `@act ni,me=#45` and it'll create the action and have it attached to your character, as well as automatically link to gen-nothing.muf(#45).


On any other MUCK, it's still as simple as doing the following:

 1. Create the action on your character.
    `@act ni=me`
 2. Link the action to $nothing/$do-nothing, different MUCKs may have a different registered name for it.
    `@link ni=$nothing.muf`
 3. That should be all you need to do for a null action that's attached to yourself.
