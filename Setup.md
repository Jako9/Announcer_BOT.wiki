## Setup Bot

#### Moderator Role
If you need help customizing the bot you can add a moderator role by using `<prefix>setModRole @role` (10). Everyone having this role is now able to use setup commands.<br>
You can check, which role is able to configure the bot by using `<prefix>modRole` (9).

#### Volume
You can change the volume at which the joinsounds are being played by using `<prefix>setModRole VOLUME` (18). The volume must be between 0 and 100, the default value is at 20%.

#### Whitelist
If there is no channel whitelisted, messages to the bot can be send in every textchannel. However, if there is at least one channel whitelisted. The bot will only work with messages which are send in a whitelisted channel. <br>
To see which channels are whitelisted, you can use `<prefix>whitelist@role` (14). <br>
To whitelist a channel, type `<prefix>whitelistAdd #channel` (21). #channel must be a channel mention.
To remove a whitelisted channel, type `<prefix>whitelistRemove #channel` (26). #channel must be a whitelisted channel mention. <br>
To make the bot work with messages of every channel again, type `<prefix>whitelistClear` (28).

#### Prefix
You can change the prefix of the bot by using `<prefix>setPrefix PREFIX` (16). PREFIX must be a character and cannot be longer than that.

#### Alias
You can change the alias of a command by using `<prefix>setAlias ID ALIAS` (17). The ID is the id of the command you want to rename. The ID for a command is the number next to it on `help` (8). The Alias is the new name of the command and has to be unique.

## Setup Locking

#### Lockable

## Setup Roles via Reaction

#### Setup Channel

#### Setup Role

#### Add Reaction
