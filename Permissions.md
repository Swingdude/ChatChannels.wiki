# Synopsis
This page is a breakdown of all the permissions in ChatChannels as of v0.5.0-BETA.
## Recommended for all users
`chatchannels.channels` - Allows a player to switch channels using the command `/channel`

`chatchannels.nick` - Allows a player to change their nickname using `/cnick`
`chatchannels.nick.other` - Allows a player to change another player's nickname.

`chatchannels.message.color` - Allows a player to use color in their messages.

`chatchannels.global` - Allows a player to use `/cg` to send global messages.

`chatchannels.pm` - Allows a player to send private messages.

`chatchannels.create` - Allows a player to create a channel using `/newchannel`.
`chatchannels.create.invite-only` - Allows a player to create an invite-only channel.
`chatchannels.create.passcode` - Allows a player to create a passcode-protected channel.

`chatchannels.invite` - Allows a player to invite someone to their invite-only channel.

`chatchannels.edit` - Allows a player to use `/cedit`.  
`chatchannels.edit.passcode` - Allows a player to edit the passcode to a channel that they own or are trusted to.  
`chatchannels.edit.color` - Allows a player to edit the color of a channel that they own or are trusted to.  
`chatchannels.edit.flags` - Allows a player to edit the flags of a channel that they own or are trusted to.  
`chatchannels.edit.override` - Allows a player to edit any channel  

`chatchannels.listchannels` - Allows a player to list all channels. Not recommended for large servers.

`chatchannels.listplayers` - Allows a player to list all players in their channel.

`chatchannels.realname` - Allows a player to find the real name of a player with a nickname.

`chatchannels.ignore` - Allows a player to ignore/unignore another player.

`chatchannels.trust` - Allows a player to trust another player to edit the channel.

`chatchannels.checkowner` - Allows a player to find the owner of their current channel.

`chatchannels.delete` - Allows a player to delete their own channel from the channel list.
`chatchannels.delete.purge` - Allows a player to delete their channel from every list in the config.

`chatchannels.ban` - Allows a player to ban or unban someone from their channel.

`chatchannels.tune` - Allows a player to tune into a channel without joining it.

`chatchannels.search` - Allows a player to search channels based on set flags.

## Recommended for admins only

`chatchannels.restore` - Allows a player to restore a channel to the channel list without overriding any properties.

`chatchannels.purge` - Allows a player to delete a channel and all of its properties from the config.

`chatchannels.reload` - Allows a player to reload the files of ChatChannels.

`chatchannels.nick.others` - Allows a player to change other player's nicknames.

`chatchannels.delete.override` - Allows a player to delete anyone's channel from the channel list.

`chatchannels.ban.override` - Allows a player to ban or unban anyone from a channel.

`chatchannels.edit.override` - Allows a player to edit any channel.

`chatchannels.invite.override` - Allows a player to invite another player to any channel. Also allows a player to join any invite-only channel.

`chatchannels.trust.override` - Allows a player to trust another player to any channel.

`chatchannels.spy` - Allows a player to enable or disable spy mode, which causes them to see all messages in all channels.

`chatchannels.mute` - Allows a player to mute/unmute another player.