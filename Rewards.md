![rewardsbanner](https://i.gyazo.com/220d9231ddf4762b77c348bfbd20c407.png)

This plugin makes use of milestones. The milestones make use of the player’s playtime. You, as the server owner, can choose different time points when the player will receive a reward. For example, the players can receive 10 gold when they have four hours of online time.

The time points used in milestones must be entered in **seconds**. It is possible to give any rewards in the form of items and even commands. The commands will be executed in the console for the player name. You can use the placeholder %playername% in the command and for the UUID %playeruuid%.

You have two possibilities to give your players rewards, namely:
* /milestone addItemToMilestone : give the player at a certain time point the item you are holding
* /milestone addCommandToMilestone : give the player at a certain time point the result of a command (e.g., crate keys or a specific chat colour).
It is possible to give players per milestone multiple items or commands. For example, it is possible to give players 5 different items (for example, a gear set together some food) by performing the addItemToMilestone command multiple times. 

You can read more about the commands [here](https://github.com/thedutchruben/TDRPlaytime/wiki/Commands#milestone-commands).