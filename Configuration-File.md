# Synopsis

Here is a piece-by-piece breakdown of the config file of the latest version of ChatChannels, 0.4.0-BETA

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

## Channel properties
Most users will not have to modify this part, as the in-game commands are sufficient to modify the channels and their properties as one pleases.


