## Command list

**Legend** : `/zhorse <command> <mandatory parameters> [optional parameters] [-i horseID] [-p playerName] [-a]`

| Command | Parameter | Description | Permission |
|  :---   |   :---    |    :---     |    :---    |
| /zh admin | \<option\> \<value1\> [value2] | Manage ZHorse files | zh.admin.* |
| /zh buy | [horse name] | Buy the horse | zh.buy |
| /zh claim | [horse name] | Claim the horse and give it a name | zh.claim |
| /zh free | | Release the horse | zh.free |
| /zh friend | \<option\> \<value\> [-p] \<player\> | Manage your friends | zh.friend.* |
| /zh give | [-p] \<player\> | Give the horse to another player | zh.give |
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

| Flag | Description | Permission |
| :--: |    :--     |    :--    |
| &#x2011;a | Enable the admin mode for the command, allowing to override most of ZHorse protections (horse ownership, claim limit, horse stats thresholds, etc.) | zh.command.admin |
| &#x2011;i&#160;horseID | d | |
| &#x2011;t&#160;player | d | |