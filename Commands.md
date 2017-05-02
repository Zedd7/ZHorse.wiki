## Command list

`/zh` is an alias for the command `/zhorse`.  \
Thus, you can created your own alias for all ZHorse commands by using the file `commands.yml` provided by Bukkit.

**Legend** : `/zhorse <command> <mandatory parameters> [optional parameters] [-i horseID] [-p playerName] [-a]`

| Command | Parameter | Description | Permission |
|  :---   |   :---    |    :---     |    :---    |
| /zh admin | \<option\> \<value1\> [value2] | Manage ZHorse files | zh.admin.* |
| /zh buy | [horse name] | Buy the horse | zh.buy |
| /zh claim | [horse name] | Claim the horse and give it a name | zh.claim |
| /zh free | | Release the horse | zh.free |
| /zh friend | \<option\> \<value\> [&#x2011;p] \<player\> | Manage your friends | zh.friend.* |
| /zh give | [&#x2011;p] \<player\> | Give the horse to another player | zh.give |
| /zh heal | | Heal the horse | zh.heal |
| /zh help | [command name] | Display the available commands | zh.help |
| /zh here | | Teleport the horse to you | zh.here |
| /zh info | | Display informations about the horse | zh.info |
| /zh kill | | Kill the horse | zh.kill |
| /zh list | | Display the list of claimed horses | zh.list |
| /zh lock | | Protect the horse against theft | zh.lock |
| /zh protect | | Prevent the horse from being hurt | zh.protect |
| /zh reload | | Reload all ZHorse's files | zh.reload |
| /zh rename | [horse name] | Rename the horse | zh.rename |
| /zh sell | [price] | Put the horse up for sale | zh.sell |
| /zh settings | \<option\> <value\> | Ajust personal settings | zh.settings.* |
| /zh share | | Share the horse with other players | zh.share |
| /zh spawn | [variant] [color] [health] [speed] [...] | Spawn a cutom horse | zh.spawn |
| /zh tame | | Tame the horse | zh.tame |
| /zh tp | | Teleport you to the horse | zh.tp |

## Advanced use

### With command flags

If you want to use ZHorse in a deeper way, you can make use of command flags in any command, as long as you have the required permission.

Flags that require an argument (`-i` and `-p`) must be separated from their argument by a space. Thus, `/zh heal -i 5` (where 5 is the horse ID) and `/zh give Arod -p Z3dd7` (where Arod is the horse name and Z3dd7 the player name) are valid, but `/zh heal -i5` or `/zh give -p Arod Z3dd7` are not.

| Flag | Description | Permission |
| :--: |    :--     |    :--    |
| &#x2011;a | Enable the admin mode for the command, allowing to override most of ZHorse protections (horse ownership, claim limit, horse stats thresholds). | zh.\<command\>.admin |
| &#x2011;i&#160;horseID | The command will target the player's horse whose ID correspond to the one provided in `horseID`, instead of targeting the horse currently mounted by the player. | |
| &#x2011;p&#160;player | The command will target the horses of the player whose name correspond to the one provided in `player`, instead of the horses of the command sender. | |

## Without command flags

If you don't understand how flags work or if don't want to use/remember them, you can just replace them with blanks or player/horse names. ZHorse will then try to automatically convert your command into a valid one in regard to command flags.

However, you cannot replace more than one flag at once (except for the `-a` flag), so if two flag parameters are required for a command (for example `/zh give -i 5 -t Z3dd7`), you must provide *at least* one of them (thus, `/zh give Arod -t Z3dd7` and `/zh give -i 5 Z3dd7` are valid but `/zh give Arod Z3dd7` is not).

| Flag | Substitute |
| :--: |    :--     |
| &#x2011;a | A **blank** if the config option `auto-admin` is set to `true` for that command. |
| &#x2011;i&#160;horseID | The **horse name** or a **blank** if you are not already mounting a horse. The flag will be replaced by the corresponding horse ID. |
| &#x2011;p&#160;player | The **player name**. The substitution consists only of omitting the flag `-p`. |