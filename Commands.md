# Synopsis
This page gives a detailed explanation of each command.

***

## Basic Commands

### /channel
Function: Switches a player's channel.  
Arguments: the channel to switch to, the passcode to the channel (if applicable)  
Syntax: `/channel <channel> [passcode]`  

***

### /cg
Function: Sends a message to global chat without having to switch channels to the global channel.  
Arguments: The message to send  
Syntax: `/cg <message>`  

***

### /newchannel
Function: Creates a new channel.  
Arguments: The name of the new channel, a passcode or "invite-only" if applicable  
Syntax: `/newchannel <channelname> [passcode]` or `/newchannel <channelname> invite-only`  

***

### /cmsg
Function: Sends a private message to a player  
Arguments: Recipient, message  
Syntax: `/cmsg <player> <message>` 

## Channel management commands

### /cedit
Function: Edits a channel's properties.
Arguments: the channel to edit, the type of editing to do, key to edit, value to edit if applicable.  
Applicable types for the key: `passcode`, `color`, `flag`  
In case of `passcode` - `key` is the old passcode and `value` is the new passcode.  
In case of `color` - `key` is the desired color and `value` is not used.  
In case of `flag` - `key` is the flag and `value` is the new value.  
Possible flags are:
* `allow-tune`, which sets who is allowed to tune,
* `join-messages`, which sets who sees channel join/leave messages, and 
* `tune-messages`, which sets who sees channel tune/untune messages.  
Possible values are: `none`, `trusted-only`, `owner-only`, and `all`.  
Syntax: `/cedit <channel> <edittype> <key> <value>`

***

### /cban
Function: Bans a player from the channel. They will be immediately moved to the default channel if they are in the channel.
Arguments: Player to ban  
Syntax: `/cban <player>`  

***

### /cpardon
Function: Unbans a player from the channel.  
Arguments: Player to unban  
Syntax: `/cpardon <player>`  

***

### /cinvite
Function: Invites/uninvites a player to an invite-only channel. The player will receive a notification when they are invited.  
Arguments: Player to invite  
Syntax: `/cinvite <player>`   

***

### /ctrust
Function: Trusts/untrusts a player to edit the current channel.  
Arguments: Player to ignore/unignore  
Syntax: `/ctrust <player>`  

***

### /cdel
Function: Deletes a channel from the channel list. Channels deleted in this manner can be restored with `/crestore` unless specified with `purge`. See `/cpurge`.  
Arguments: Channel to delete, purge if applicable  
Syntax: `/cdel <channel> [purge]`  

## Miscellaneous commands

### /cnick
Function: Changes a player's nickname.  
Arguments: The new nickname, the name of the player whose nickname to switch (if applicable)  
Syntax: `/cnick <nickname> [target]`  

***

### /crealname
Function: Finds the real name of a player.  
Arguments: Player to find the real name of  
Syntax: `/crealname <player`  

***

### /clist
Function: Lists all channels.  
Arguments: none  
Syntax: `/clist`  

***

### /cplayers
Function: Lists all players in one's channel.  
Arguments: none  
Syntax: `/cplayers`  

***

### /cowner
Function: Finds the owner of the current channel.  
Arguments: none  
Syntax: `/cowner`  

***

### /csearch
Function: Searches the channel based on set parameters. See page. 
Arguments: The flag(s) to search by and the search parameter(s).  
Applicable flags are:
* `-u`, which searches by user,  
* `-o`, which searches by owner of the channel,  
* `-n`, which searches by name (any part), and
* `-s`, which searches by starting characters.  
Syntax: `/csearch <flag> <searchparam> <flag> <searchparam>...` 

***

### /ctune
Function: Tunes into or out of a channel without joining it. One who is tuned int0 a channel will receive all messages from it but will not speak in it.  
Arguments: Channel to tune into  
Syntax: `/ctune <channel>`  

***

### /cignore
Function: Ignores/unignores a player.  
Arguments: Player to ignore/unignore  
Syntax: `/cignore <player>`  

***

## Admin-only commands

### /cspy
Function: Allows a player to see all messages in all channels.  
Arguments: none  
Syntax: `/cspy`  

***

### /cmute
Function: Mutes or unmakes a player.  
Arguments: Player to be muted  
Syntax: `/cmute <player>`  

***

### /crestore
Function: Adds a channel to the channel list without overwriting the existing properties. Does not check if the channel actually existed. Used for restoring channels deleted with `/cdel`  
Arguments: Channel to restore.  
Syntax: `/crestore <channel>`   

***

### /cpurge
Function: Deletes a channel and all of its properties from the config file.  
Arguments: Channel to purge.  
Syntax: `/crestore <channel>`     