# Synopsis
This is the quick guide to setting up ChatChannels on your server.
## Installation
Install this plugin like any other Bukkit plugin.
1. Download the .jar file
2. Drag the .jar file into the "plugins" file
3. Restart your server and let ChatChannels generate its config files.
Congratulations! ChatChannels is now installed on your server!
## Configuration
The configuration is set up to default values that will work right out of the box.  
If needed, [the configuration page](https://github.com/nlspector/ChatChannels/wiki/Configuration-File) has information on each value, though each is fairly self-explanatory.
## Permissions
ChatChannels has prefabricated permission sets designed for easy setup! They are:
* `chatchannels.basic`
* `chatchannels.channelcreate`
* `chatchannels.admin`
### Basic
This permission set allows the following six actions:
* Switching channels with `/channel`
* Talking in global with `/cg`
* Sending private messages with `/cmsg`
* Finding someone's real name with `/crealname`
* Tuning into a channel with `/ctune`
* Ignoring a player with `/cignore`
### Channel Creation
This permission set adds every permission pertaining to channel creation and modification. These are:
* `chatchannels.create`
* `chatchannels.edit`
* `chatchannels.edit.passcode`
* `chatchannels.edit.color`
* `chatchannels.edit.flags`
* `chatchannels.ban`
* `chatchannels.delete`
* `chatchannels.delete.purge`
* `chatchannels.create.passcode`
* `chatchannels.create.invite-only`
* `chatchannels.invite`
* `chatchannels.trust`
### Admin
This gives every single permission, like `chatchannels.*`. 

***

Add these permissions to their respective group and you will be set! Consider adding cosmetic privileges, such as `chatchannels.message.color` or `chatchannels.nick`, to premium groups.'

In addition, it is suggested to remove permissions to use non-ChatChannels commands that have a ChatChannels alternative, such as `/nick` or `/msg`, from all users. Automatic command replacement will be released in the future.

## Using the plugin.
Type in chat, and your message will automatically come out through ChatChannels! There are no commands to enable/disable it, as it will automatically intercept all chat messages 
