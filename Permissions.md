In order to give **administrator access** to a player, give him the `zh.*` permission. This permission is automatically given to server operators.\
It should not be confused with `zh.admin.*`, `zh.admin`, `zh.*.admin` or `zh.<command>.admin` as those permissions deal with the command `/zh admin` and the admin mode of commands.

You can give **access to the basic set** of commands and functionalities with the `zh.use` permission.  \
To block a few commands in the basic set, give the `zh.use` permission and deny any unwanted permission. This way, you won't need to update the permissions every time a new command is added.

In order **to use a command, a player must own the related permission** `zh.<command>`.  \
Sub-commands work in the same way : `zh.<command>.<sub-command>`.

| Main permission | Child permission | Effect |
| :---            | :---             | :---   |
| zh.\* | zh.\*.admin<br> zh.\*.free<br> zh.admin.\*<br> zh.edit<br> zh.reload<br> zh.spawn<br> zh.tame<br> zh.use | Grant administrator access to ZHorse |
| zh.*.admin | zh.\<all&#160;commands\>.admin | Allow the use of the admin mode for all commands |
| zh.*.free | zh.\<all&#160;commands\>.free | Allow free use of all commands |
| zh.use | zh.buy<br> zh.claim<br> zh.give<br> zh.free<br> zh.friend.\*<br> zh.heal<br> zh.info<br> zh.kill<br> zh.help<br> zh.here<br> zh.list<br> zh.lock<br> zh.protect<br> zh.rename<br> zh.rez<br> zh.sell<br> zh.settings.\*<br> zh.share<br> zh.stable.\*<br> zh.tp | Grant access to the basic set of commands and functionalities |
| zh.admin.* | zh.admin<br> zh.admin.burial<br> zh.admin.clear<br> zh.admin.import | Grant access to all sub-commands of `/zh admin` |
| zh.friend.* | zh.friend<br> zh.friend.add<br> zh.friend.list<br> zh.friend.remove | Grant access to all sub-commands of `/zh friend` |
| zh.settings.* | zh.settings<br> zh.settings.favorite<br> zh.settings.language<br> zh.settings.stats<br> zh.settings.swap | Grant access to all sub-commands of `/zh settings` |
| zh.stable.* | zh.stable<br> zh.stable.go<br> zh.stable.set<br> zh.stable.unset | Grant access to all sub-commands of `/zh stable` |
| zh.\<command\> | | Grant access to the specified command |
| zh.\<command\>.admin | | Allow the use of the admin mode for the specified command |
| zh.\<command\>.free | | Allow free use of the specified command |