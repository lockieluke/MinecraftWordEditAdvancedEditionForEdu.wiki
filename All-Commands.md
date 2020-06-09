# All Commands in Minecraft WordEdit Advanced Edition For Minecraft Education Edition

Commands mentioned below are often for the newest version of Minecraft WordEdit Advanced Edition For Minecraft Education Edition, please upgrade to the latest version of the product.

### Basic Commands
`set1` Assign the first position

`set2` Assign the second position

`build + blockid + block data-id(e.g. color)` Fill with the block you mentioned from the first position to second position with the replace method

`querypos` Show the assigned positions(the positions will be presented as `null` when you didn't assign any position)

`clearpos` Clear the assigned positions

`helpblock` Show the block ids of different blocks(the information may not be accurate please consider using [this](https://minecraft-ids.grahamedgecombe.com/))

### Give Commands
`givepositionchooser` Give the position chooser
`givebarrier` Give the barrier
`giveep` Give the ender pearl

### Clear Commands
`clearareadcloud` Clear all area effect clouds in the world

`cleareffect` Clear the effect you are having

`cleareffect @a` Clear the effect everyone is having

### Agent Build Commands(**Stable now!!!**) _To access the agent's inventory, right click on your agent_
`abuildfast` Fill with the block you put into the slot one of the agent's inventory**(This build method doesn't capture the block data-id of your block e.g. the color of wools)**

`abuildadv` Fill with the block you put into the slot one of the agent's inventory (This build method captures the block data-id of your block, it means it can identify the color of the wool and things like that. But this function may appear to be slower than the `abuildfast` build method.) **This one is pretty _SLOW_!!!**

`abuildrnd + how many blocks did you put in?` This function is relatively the same as `abuildadv` but this randomly build with the blocks you gave to the agent(Remember to put the blocks starting from the top left corner without blank blocks between them)

`aclear` Clear the agent's inventory

`atp` Teleport your agent to your current position

### Preferences
`exp` Enable the experimental functions and settings

### Building Management
`copy` Copy the selected region(building) to your clipboard(Please select the region using the golden sword or set1/set2 commands)

`paste` Paste the building copied to your clipboard previously to the current position

`move` Move the selected region(building) to your clipboard(Please select the region using the golden sword or set1/set2 commands)

`delete` Delete the selected region(build)(Please select the region using the golden sword or set1/set2 commands)

`duplicate` Copy the selected region and then paste the selected region to your current position

`pastedirection + direction` Paste the copied region to the current position facing the direction specified(0=East, 1=South, 2=West, 3=North) **e.g. `pastedirection 0`**

See other wiki pages if you don't know how to use these.