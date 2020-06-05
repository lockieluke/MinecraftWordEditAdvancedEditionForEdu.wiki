# How To Build with Commands

## Regular Build Method `build`
* After choosing the positions with the **Position Commands** or **Position Chooser**, enter the command `build` with the block id and block data-id(optional) attached to the back of the `build` command

Example 1: `build 0` **-** this fills into your selected region with air
Example 2: `build 35 1` **-** this fills into your selected region with orange wool
Example 3: `build 35` this fills into your selected region only with the while color of the wool

See [this](https://minecraft-ids.grahamedgecombe.com/) for blocks id

## Agent Fast Build Method `abuildfast`  
The `abuildfast` command does not identify the block data-id(e.g. color of the block) of the block you put into the agent's inventory.  However, it appears to be much faster than the `abuildadv` command.  **Recommend using this method if you are working with the blocks that don't require a block data id to specify the wanted color or type**

* After choosing the positions with the **Position Commands** or the **Position Chooser**, right-click your agent.(If you can't see your agent, please use the `atp` command to teleport your agent to your current position)  
* Put your block you want the agent to fill with to the top left slot of your agent's inventory
* Enter the command `abuildfast`, the agent should have filled with the given block in a second

## Agent Advance Build Method `abuildadv`  
The `abuildadv` command identifies the block data-id(e.g. color of the block) of the block you put into the agent's inventory.  However, it appears to be much slower than the `abuildfast` command.

* After choosing the positions with the **Position Commands** or the **Position Chooser**, right-click your agent.(If you can't see your agent, please use the `atp` command to teleport your agent to your current position)  
* Put your block you want the agent to fill with to the top left slot of your agent's inventory
* Enter the command `abuildadv, the agent should have started filling with the given block in a second.