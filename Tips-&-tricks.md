## General

### How to read command usages ?
Let's take the command `/zh give (-i horseID) (-p) playerName` for example, this syntax means that you **have to** provide a player name, but using the `-p` flag identifier and providing the `-i horseID` flag is **optional** (It however gives you better control on the command).  \
In other words, ZHorse will be happy with `/zh give Z3dd7` as a command instance (Give the horse you are mounting to Z3dd7) but will also accept `/zh give -i 5 -p Z3dd7` (Give your 5th horse to Z3dd7).  \
Take a look at the [Command page](https://github.com/Xibalba/ZHorse/wiki/Commands) to learn how to master ZHorse commands.

### How to withdraw a horse from sale ?
Once a horse has been put up for sale using the `/zh sell <price>` command, it can be withdrawn from sale using the same command but with the price left blank.  \
Claiming or giving a horse on sale will also withdraw it from sale.

### How to use /zh spawn ?
First, type `/zh help spawn`. A list of horse variants, styles and colors will be displayed to you, in addition to the command usage :

<p align="center">
<code>/zh spawn (variant) (style) (color) ('tamed') ('baby') (health):(speed%):(jump%) (strength)</code>
</p>

As all arguments are between parenthesis, you can skip or swap any of them. However, if you provide either the health, speed or jump argument, you **must** provide the two colons `::` and insert the desired horse statistic at the adequate position.  \
Take note that the values of the speed and the jump strength must be given accordingly to the stats display mode that you have chosen with the `/zh settings stats <display mode>` command.  \
Also, `tamed` and `baby` are to be written in full, while `strength` defines how many items a llama chest can hold (see ["Strength"  NBT-tag on Minecraft wiki](http://minecraft.gamepedia.com/Llama#Data_values)).

Let's now take a look at the following valid examples :

| Command | Effect |
|   :--   |  :--   |
| /zh&#160;spawn | Spawn a random horse, donkey, mule or llama with random appearance and statistics. |
| /zh&#160;spawn&#160;zombie&#160;tamed&#160;baby | Spawn a tamed baby undead horse. (undead_horse, undead, zombie and zomb are also valid). |
| /zh&#160;spawn&#160;tamed&#160;donkey&#160;20:15%:50% | Spawn a tamed donkey with 20 hearts, 15% of the max speed and 50% of the max jump strength. |
| /zh spawn whitefield chestnust 20::50 | Spawn a wild horse with custom appearance, 20 hearts, 50% of the max jump strength and a random speed. (Note that you can also skip the '%' char) |
| /zh spawn baby :30%: mule tamed | Spawn a tamed baby mule with 30% of the max speed and random hearts and jump strength. |
| /zh spawn lama creamy 4 | Spawn a wild llama with custom appearance and a strength of 4, meaning it can carry 3*4 = 12 stacks in its chest. |

### What does /zh friend add Z3dd7 do ?
Having a player in your friends list will allow him to bypass protections of your horse and thus consider it as shared. However, that player won't be able to execute more commands than before on that horse (/zh kill, for example, won't work).

### How to protect horses against dragon's breath ?
Currently, the protection against "DRAGON_BREATH" is available for use in config but is not used by Bukkit/Spigot. Use "ENTITY" instead.

### How to import data from an old database ?
Since version 1.6.0 YAML database is no longer supported, MySQL (complex but powerful) or SQLite (simple but slow) are to be used instead.
To update from version 1.5.2 to 1.6.0+, follow the steps below :
Stop your server
Delete or rename config.yml to generate the new options
Delete or rename any locale file to generate the new messages
Update ZHorse.jar to version 1.6.0 or newer
Restart your server
Configure the parameters for the database you want to use in config
Execute /zh reload to apply the changes
Execute /zh admin import yaml to import your old data into your new database (more details in the next chapter)

### How to use /zh admin import ?
This command is to use only if you plan to switch to another database (YAML to MySQL/SQLite, SQLite to MySQL or MySQL to SQLite).
The conflict policy is to ignore changes for already existing records. So avoid using this command if your new ZHorse database is already partially filled after days of use.
If ZHorse is not already using the new database, you must configure the config to do so, and execute /zh reload to apply the changes.
Then, execute /zh admin import <old_database> to automatically import your old data into your new database.
Common mistakes :
If a player is told that his claim limit has been reached but, according to the config, it should not : It is very likely that the Groups config section has been wrongly configured.
If the player belongs to the permission group ExampleGroup, make sure that there is an entry for this group in ZHorse's config (the name of the group must match !) and that the claim-limit is greater than 0.

## Incompatibility fixes :

### If a horse can not be teleported or spawned (become invisible) in a Worldguard region in which the flag "mob-spawning" is denied, set "block-plugin-spawning" to "false" in Worldguard's config.

### If a player is told he can not unmount a horse, set the concerned region's Worldguard "ride" flag to allow.

### If a player try to mount a locked horse and ends up stucked in an infinite mount-unmount loop, update the plugin "HorseTpWithMe".