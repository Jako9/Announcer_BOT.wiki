<center> <h2> Setup Bot </h2> </center>>

#### Moderator Role
If you need help customizing the bot you can add a moderator role by using `setModRole @role` (10). Everyone having this role is now able to use setup commands.<br>
You can check, which role is able to configure the bot by using `modRole` (9).

#### Volume
You can change the volume at which the joinsounds are being played by using `setModRole VOLUME` (18). The _VOLUME_ must be between 0 and 100, the default value is at 20%.

#### Whitelist
If there is no channel whitelisted, messages to the bot can be send in every textchannel. However, if there is at least one channel whitelisted. The bot will only work with messages which are send in a whitelisted channel.

To see which channels are whitelisted, you can use `whitelist` (14).

To whitelist a channel, type `whitelistAdd #channel` (21). _#channel_ must be a channel mention.

To remove a whitelisted channel, type `whitelistRemove #channel` (26). _#channel_ must be a whitelisted channel mention.

To make the bot work with messages of every channel again, type `whitelistClear` (28).

#### Prefix
You can change the prefix of the bot by using `setPrefix PREFIX` (16). _PREFIX_ must be a character and cannot be longer than that.

#### Alias
You can change the alias of a command by using `setAlias ID ALIAS` (17). The _ID_ is the id of the command you want to rename. The ID for a command is the number next to it on `help` (8). The _ALIAS_ is the new name of the command and has to be unique.

## Setup Locking

#### Lockable

## Setup Roles via Reaction

#### Setup Channel

#### Setup Role

#### Add Reaction
