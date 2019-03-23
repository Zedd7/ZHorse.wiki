## Command list

The main ZHorse command is `/zhorse`, for which the alias `/zh` is provided.  \
You can create your own alias for all ZHorse commands by using the file `commands.yml` provided by Bukkit (see [related tutorial](https://bukkit.gamepedia.com/Commands.yml)).

**Legend** : `/zhorse <command> <mandatory parameters> [optional parameters]`

| Command | Parameter | Description | Permission | Console |
|  :---   |   :---    |    :---     |    :---    |    :---    |
| /zh&#160;admin | \<sub-command\> \<value1\> [value2] | Manage ZHorse files | zh.admin.* | No |
| /zh&#160;buy | [horse name] | Buy the horse | zh.buy | No |
| /zh&#160;claim | [horse name] | Claim the horse and give it a name | zh.claim | No |
| /zh&#160;edit | [health] [speed] [...] | Edit statistics of the horse | zh.edit | No |
| /zh&#160;free | | Release the horse | zh.free | No |
| [/zh&#160;friend](https://github.com/Zedd7/ZHorse/wiki/Tips-&-tricks#what-does-zh-friend-add-z3dd7-do-) | \<sub-command\> [player] | Manage your friends | zh.friend.* | No |
| /zh&#160;give | [&#x2011;p] \<player\> | Give the horse to another player | zh.give | No |
| /zh&#160;heal | | Heal the horse | zh.heal | No |
| /zh&#160;help | [#page \| command name] | Display the available commands | zh.help | Yes |
| /zh&#160;here | | Teleport the horse to you | zh.here | No |
| /zh&#160;info | | Display informations about the horse | zh.info | No |
| /zh&#160;kill | | Kill the horse | zh.kill | No |
| /zh&#160;list | [#page] | Display the list of claimed horses | zh.list | No |
| /zh&#160;lock | | Protect the horse against theft | zh.lock | No |
| /zh&#160;protect | | Prevent the horse from being hurt | zh.protect | No |
| /zh&#160;reload | | Reload all ZHorse's files | zh.reload | Yes |
| /zh&#160;rename | [horse name] | Rename the horse | zh.rename | No |
| /zh&#160;rez | [horse name] | Resurrect the most recently dead horse | zh.rez | No |
| [/zh&#160;sell](https://github.com/Zedd7/ZHorse/wiki/Tips-&-tricks#how-to-withdraw-a-horse-from-sale-) | [price] | Put the horse up for sale | zh.sell | No |
| /zh&#160;settings | \<option\> <value\> | Ajust personal settings | zh.settings.* | No |
| /zh&#160;share | | Share the horse with other players | zh.share | No |
| [/zh&#160;spawn](https://github.com/Zedd7/ZHorse/wiki/Tips-&-tricks#how-to-use-zh-spawn-) | [[-v] variant] [health] [speed] [...] | Spawn a custom horse | zh.spawn | No |
| /zh&#160;stable| \<sub-command\> | Manage the horse's stable | zh.stable | No |
| /zh&#160;tame | | Tame the horse | zh.tame | No |
| /zh&#160;tp | | Teleport you to the horse | zh.tp | No |

### `/zh admin` sub-command list

| Sub-command | Parameter | Description | Permission |
|  :---   |   :---    |    :---     |    :---    |
| /zh&#160;admin&#160;burial | [&#x2011;p] \<player\> | Clear all dead horses from the database | zh.admin.burial |
| /zh&#160;admin&#160;clear | [&#x2011;p] \<player\> | Clear a living horse from the database | zh.admin.clear |
| [/zh&#160;admin&#160;import](https://github.com/Zedd7/ZHorse/wiki/Tips-&-tricks#how-to-use-zh-admin-import-) | \<database\> | Import external data in your current database | zh.admin.import |

### `/zh friend` sub-command list

| Sub-command | Parameter | Description | Permission |
|  :---   |   :---    |    :---     |    :---    |
| /zh&#160;friend&#160;add | [&#x2011;p] \<player\> | Add a player to your friends list | zh.friend.add |
| /zh&#160;friend&#160;list | | Display your friends list | zh.friend.list |
| /zh&#160;friend&#160;remove | [&#x2011;p] \<player\> | Remove a player from your friends list | zh.friend.remove |

### `/zh settings` sub-command list

| Sub-command | Parameter | Description | Permission |
|  :---   |   :---    |    :---     |    :---    |
| /zh&#160;settings&#160;favorite | [&#x2011;i] \<horse ID\> | Define your favorite horse | zh.settings.favorite |
| /zh&#160;settings&#160;language | \<language\> | Define the language of notifications | zh.settings.language |
| /zh&#160;settings&#160;stats | \<display mode\> | Define horse stats display mode | zh.settings.stats |
| /zh&#160;settings&#160;swap | \<horse ID 1\> \<horse ID 2\> | Swap two horse IDs | zh.settings.swap |

### `/zh stable` sub-command list

| Sub-command | Parameter | Description | Permission |
|  :---   |   :---    |    :---     |    :---    |
| /zh&#160;stable&#160;go | | Teleport your Horse to your stable | zh.stable.go |
| /zh&#160;stable&#160;set | | Setting the current location to as your stable location | zh.stable.set |
| /zh&#160;stable&#160;unset | | Remove your defined stable | zh.stable.unset |

## Advanced use

### With command flags

If you want to use ZHorse in a deeper way, you can make use of command flags in any command, as long as you have the required permission.

Flags that require an argument (`-i` and `-p`) must be separated from their argument by a space. Thus, `/zh heal -i 5` (where 5 is the horse ID) and `/zh give Arod -p Z3dd7` (where Arod is the horse name and Z3dd7 the player name) are valid, but `/zh heal -i5` or `/zh give -p Arod Z3dd7` are not.

| Flag | Description | Permission |
| :--: |    :--     |    :--    |
| &#x2011;a | Enable the admin mode for the command, allowing to override most of ZHorse protections (horse ownership, claim limit, horse stats thresholds, and much more). | zh.\<command\>.admin |
| &#x2011;i&#160;horse&#160;ID | The command will target the player's horse whose ID correspond to the one provided in `horse ID`, instead of targeting the horse currently mounted by the player. | |
| &#x2011;p&#160;player | The command will target the horses of the player whose name correspond to the one provided in `player`, instead of the horses of the command sender. | |

### Without command flags

If you don't understand how flags work or if don't want to use/remember them, you can just replace them with blanks or player/horse names. ZHorse will then try to automatically convert your command into a valid one in regard to command flags.

However, you cannot replace more than one flag at once (except for the `-a` flag), so if two flag parameters are required for a command (for example `/zh give -i 5 -p Z3dd7`), you must provide *at least* one of them (thus, `/zh give Arod -p Z3dd7` and `/zh give -i 5 Z3dd7` are valid but `/zh give Arod Z3dd7` is not).

| Flag | Substitute |
| :--: |    :--     |
| &#x2011;a | A **blank** if the config option `auto-admin` is set to `true` for that command. |
| &#x2011;i&#160;horse ID | The **horse name** or a **blank** if you are not already mounting a horse. The flag will be replaced by the corresponding horse ID. |
| &#x2011;p&#160;player | The **player name**. The substitution consists only of omitting the flag `-p`. |

Another trick is to define a favorite horse ID (`1` by default) by the mean of the command `/zh settings favorite` and to leave the field of the horse ID/name blank (just as when you are mounting a horse) in order for it to be automatically replaced by your favorite horse ID.

## Examples

| Command | Effect |
|   :--   |  :--   |
| /zh&#160;help&#160;2 | Display the second page of commands you have access to. |
| /zh&#160;help&#160;&#x2011;a | Display the first page of commands, including those you don't have access to. (Bypass any protection in the process) |
| /zh&#160;help&#160;&#x2011;p&#160;Z3dd7 | Display all commands Z3dd7 has access to. |
| /zh&#160;claim | Claim the horse you are mounting and give it a random name. |
| /zh&#160;claim&#160;Arod | Claim the horse you are mounting and give it the name Arod. |
| /zh&#160;claim&#160;&#x2011;i&#160;3&#160;&#x2011;a | Claim the horse of id 3 that is already belonging to you and give it its previous name. (Bypass any protection in the process) |
| /zh&#160;claim&#160;&#x2011;i&#160;2&#160;Pegasus&#160;&#x2011;p&#160;Z3dd7&#160;&#x2011;a | Claim the horse of id 2 belonging to Z3dd7 and give it the name Pegasus. (Bypass any protection in the process) |
| /zh&#160;give&#160;Z3dd7 | Give you favorite horse (or the one you are mounting) to Z3dd7. |
| /zh&#160;tp&#160;&#x2011;i&#160;1 | Teleport yourself to your horse of id 1. |
| /zh&#160;tp | Teleport yourself to your favorite horse (or the one you are mounting). |
| /zh&#160;here&#160;&#x2011;p&#160;Z3dd7&#160;&#x2011;a&#160;&#x2011;i&#160;4 | Teleport the horse of id 4 belonging to Z3dd7 to yourself. (Bypass any protection in the process) |