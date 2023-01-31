# Foreword
All commands and command-related permissions can be changed! All that follows are the default settings!<br>
<b>Tip: If only one permission is to be assigned for a permission group to make everything a bit easier, you can use this for all commands in commands.yml. This saves you work. Simply drag the Yaml over to the other servers.</b>

# Meaning of characters
Characters are always used for commands to describe states. So here is a list to help you understand.
* [] = argument is optional
* <> = argument must be inserted
* [<> <> []] = argument series is optional, but if used, argument 1 and 2 are mandatory, argument 3 is still optional
* <[] <>> [] [] = A series of arguments is mandatory, but if 2 arguments are specified, the 1st argument is no longer optional.
* Page numbers always start at 0.

# Commands
|Usage|Description|
|---------|---------|
|/bup|InfoCommand for all commands of the BUP plugin, which you have the permission for.|
|/bottle|Displays how much exp you currently have, how much exp is coming in and out of bottles and thus how many bottles you could fill.|
|/bottle calculate [level]|Calculates how much exp bottle can be used or filled up to a certain level.|
|/bottle fill [number:use(bottle or level etc.)]|Fills the total player exp into glass bottles or a certain number of bottles. Optional up to a certain level.
|/bottle use [Number:Useage(bottle or level etc.)]|Open and use all or the specified number of experience bottles to absorb their exp. Optional up to a certain level.