# Setup Bot

#### Moderator Role
If you need help customizing the bot you can add a moderator role by using `setModRole @role` (10). Everyone having this role is now able to use setup commands.<br>
You can check, which role is able to configure the bot by using `modRole` (9).

#### Volume
You can change the volume at which the joinsounds are being played by using `setModRole VOLUME` (18). The _VOLUME_ must be between 0 and 100, the default value is at 20%.

#### Whitelist
If there is no channel whitelisted, messages to the bot can be send in every textchannel. However, if there is at least one channel whitelisted. The bot will only work with messages which are send in a whitelisted channel. By defualt no channel is whitelisted.

To see which channels are whitelisted, you can use `whitelist` (14).

To whitelist a channel, type `whitelistAdd #channel` (21). _#channel_ must be a channel mention.

To remove a whitelisted channel, type `whitelistRemove #channel` (26). _#channel_ must be a whitelisted channel mention.

To make the bot work with messages of every channel again, type `whitelistClear` (28).

#### Prefix
You can change the prefix of the bot by using `setPrefix PREFIX` (16). _PREFIX_ must be one character and cannot be longer than that.

#### Alias
You can change the alias of a command by using `setAlias ID ALIAS` (17). The _ID_ is the id of the command you want to rename. The ID for a command is the number next to it on `help` (8). The _ALIAS_ is the new name of the command and has to be unique. It can also be 40 characters long **at most**.

# Setup Locking

#### Lockable

All channels, that are lockable, can be locked by every user. When locked, channels cannot be joined by normal users, however they can still be joined by admins. By default no channel is lockable.

To see which channels are lockable, you can use `lockable` (15).

To allow a channel to be locked, type `lockableAdd` (22). For this to work, you must be in a voicechannel. The voicechannel you are in, will be lockable afterwards.

To ban a channel from being locked, type `lockableRemove` (27). For this to work, you must be in a lockable voicechannel. The voicechannel you are in, will no longer be lockable afterwards.

To ban all channels on your server from being lockable, type `lockableClear` (29).

# Setup Roles via Reaction

#### Setup Channel

The reaction channel is the channel, the reaction message is part of. The reaction message is a simple **pinned** message, that must be created **before** the reaction channel is set up.

It should be the only pinned message in that channel.

It should always be part of the last 50 messages of that channel, otherwise the reaction will not work.

Finally, you can set up the reaction channel using `setReactionChannel #channel`(20).<br>
The reaction message should be added automatically, if you followed the steps until now.

If you have pinned the message but the bot says otherwise, just try again. If it still doesn't work, try unpinning and pinning the message.

**IMPORTANT**<br>
The role of the bot _(announcer)_ must be **above** all roles that should be given via reaction. If it is below these roles, the bot does not have the permission to distribute those roles and can therefore not function properly

To remove the reaction channel and therefore disable roles via reaction, use `removeReactionChannel`(25).

To see, which channel is currently being reacted in, use `reactionChannel`(13).

#### Setup Role

You **can** specify a role, which is given with **every** reaction of a user. This could be used as a way to force people to read and react to the reaction message before interacting with the server. After their first reaction, the user would be having the default role and they would be able to see all default channels. <br>
If not set, every reaction will only give the role of **that** specific reaction.

To see the reaction role, you can type `reactionRole` (12).

To change the reaction role, type `setReactionRole @role` (19).

#### Add Reaction

You can add reactions to the message **after** you have set up the reaction channel. You **have** to add the reactions via the bot and not by yourself!<br>
The bot will react to the pinned message in the reaction channel and the setup is complete.

You can react using `addReaction emoji` (23). The _emoji_ must be a custom emoji and not a default one. It must be added through _server settings → emoji → upload emoji_. The emoji must have the exact same name as the role has, that should be given when reacting with that emoji.<br>
There can be multiple reactions on one message.
