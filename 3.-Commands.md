There are many commands in the game to make the character do something, like move, pick an object or use it. We can classify them in [Movement Cmds](https://github.com/SimonStoyanov/The_Shinning.Zork-Like_Game/wiki/Commands#movement-commands), [Item Cmds](https://github.com/SimonStoyanov/The_Shinning.Zork-Like_Game/wiki/Commands#item-commands), [Combat Cmds](https://github.com/SimonStoyanov/The_Shinning.Zork-Like_Game/wiki/Commands#combat-commands) and [Miscellaneous Cmds](https://github.com/SimonStoyanov/The_Shinning.Zork-Like_Game/wiki/Commands#misc-commands).

## Movement Commands
For controlling your character you will need to type the command "Go [Direction]" or just writting the Direction Command. The Directions Commands are:
* "North" or "n"
* "South" or "s"
* "East" or "e"
* "West" or "w"
* Commands as "NorthWest" or "ne", "SouthEast" or "se" and so on are valid too.
* You can also use "in", "out" and "into" as Direction Commands for specific situations.

## Item Commands
### Pick Items
To pick a specified item you should type the command "Get [Item](Item)" or "Take [Item](Item)". You can also use the command "Get all" or "Take all" for taking all the items of the room and putting them into your inventory.

You can drop the items you have for taking a more relevant one. The commands are "Drop [Item](Item)" for placing it into the Room and "Throw [Item](Item) at [Location (need to add Locations in "The World" page)](The World)" for throwing it into something.

### Using Items
After taking an item you will probably want to use it. Worry not, the command used for this are:
* "Read [Item](Item)" -> if the Item is readable.
* "Turn [Control] with [Item](Item)" -> attempts to operate the control with the item(Item).
* "Turn on/off [Item]" -> Turns on/off the Item.
* "Move [Object](Item)" -> Moves a large object taht cannot be picked up.
* You can also break an item with the command "Break [Item](Item) with [Item](Item)".
* In addition, you can tie an item to an object with "Tie [Item](Item) to [Object](Item)".

## Combat Commands
In combat you have different commands to use, as "Attack [Creature(Add Bestiary in "NPCs" page)](NPCs) with [Item](Item)" or "Kill [Creature(Add Bestiary in "NPCs" page)](NPCs) with [Item](Item)".

## Misc Commands