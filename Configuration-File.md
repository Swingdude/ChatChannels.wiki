# Synopsis

Here is a piece-by-piece breakdown of the config file of the latest version of ChatChannels, 0.5.0-BETA.

***

## Configurable values

### colors
In the config file:
```
    colors:
      PrimaryChannelSwitch: YELLOW
      SecondaryChannelSwitch: AQUA
      error: RED
```
Function: These values will change the color of the text outputted when ChatChannels sends a message.

***

### local_chat_range
In the config file:
```
    local_chat_range:250
```
Function: This is the range for local chat, measured in a square extending the given amount of blocks in all cardinal directions. For example, a value of 250 would give a square of size 501x501 (250 in each direction + 1 for the player's current block) centered around each player.

***

### default_channel
In the config file:
```
    default_channel:red
```
Function: This is the default channel for new players. If you would like to disable automatic joining of channels, put this value as "noChannel." ChatChannels will throw an error on startup if this is not a valid, all-lowercase channel; however, if "noChannel" is the default channel, ChatChannels will still function despite the errors.

***

### give_CCDev_prefix
In the config file:
```
    give_CCDev_prefix:true
```
Function: This gives any developers or contributors to ChatChannels a special prefix.

***

### nick_max_length
In the config file:
```
    nick-max-length: 15
```
Function: This is the maximum length of a nickname AFTER formatting. For example, the nickname `&lBold` would be measured as having a length of four, not six.

***

## Channel properties
Most users will not have to modify this part, as the in-game commands are sufficient to modify the channels and their properties as one pleases.

### channels
In the config file:
```
    channels:
    - blue
    - red
    - local
    - global
```
Function: This is the list of non-hidden, non-deleted channels. The commands /csearch and /clist only use this list.

***

### invite-only-channels
In the config file:
```
    invite-only-channels:
    - admin
```
Function: This is the list of hidden, non-deleted channels. They will NOT be listed with /csearch or /clist at any point, even after one is invited. When a non-invited player attempts to join an invite-only-channel, the error message will read "That channel doesn't exist!" However, when an invited player joins, it will function as a normal channel.

***

### invitees
In the config file:
```
    invitees:
      admin: []
```
Function: This is the list of invited players to each invite-only channel.

***

### passcodes
In the config file:
```
    passcodes:
      red: n/a
      blue: n/a
      global: n/a
      local: n/a
      admin: n/a
```
Function: This is the list of passcodes for each channel. "n/a" signifies an unchangeable no-password-required channel, and "default" and "none" signify changeable no-password-required channels. All other values, case-sensitive, will be treated as passcodes.

***

### channelcolor
In the config file:
```
    channelcolor:
      red: RED
      blue: BLUE
      global: WHITE
      local: WHITE
      admin: RED
```
Function: This is the list of all channel colors. "global" and "local" will NOT be read from.

***

### cowner
In the config file:
```
    cowner:
      red: no_owner
      blue: no_owner
      global: no_owner
      local: no_owner
      admin: no_owner
```
Function: This is the list of owners of each channel.

***

### ctrusted
In the config file:
```
    ctrusted:
      red: false
      blue: false
      global: false
      local: false
      admin: false
```
Function: This is the list of trusted members for each channel. The "false" value is arbitrary (and perhaps misleading), as the five default channels cannot have trusted members.

***

### cban
In the config file:
```
    cban:
      red: []
      blue: []
      admin: []
```
Function: This is the list of banned members for each channel. The "[]" is a placeholder for a list of UUIDs.

***

### cflags
In the config file (snippet):
```
    passcodes:
      red:
        join-messages: none
        tune-messages: none
        allow-tune: all
```
Function: This is the list of flags for each channel. These can be modified for each channel in game with /cedit.

***