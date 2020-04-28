Here is a list of all available commands.  
Refer to the [Permissions](https://github.com/AuraDevelopmentTeam/BungeeChat2/wiki/Permissions) page for permission nodes and explanation of each command.

`<words>` = required parameter  
`[words]` = optional parameter

_(Commands entered on the console do not require the slash)_

# Overview

| Command | Usage | Permission | Can be run from console |
| --- | --- | --- | --- |
| [bungeechat](#bungeechat) | `/bungeechat` | None | :heavy_check_mark: |
| [reload](#reload) | `/bungeechat reload` | `bungeechat.admin.reload` | :heavy_check_mark: |
| [setprefix](#setprefix) | `/bungeechat setprefix <player> [prefix]` | `bungeechat.command.setprefix` | :heavy_check_mark: |
| [setsuffix](#setsuffix) | `/bungeechat setsuffix <player> [suffix]` | `bungeechat.command.setsuffix` | :heavy_check_mark: |
| [modules](#modules) | `/bungeechat modules` | `bungeechat.command.modules` | :heavy_check_mark: |
| [alert](#alert) | `/alert <message>` | `bungeechat.command.alert` | :heavy_check_mark: |
| [global](#global) | `/global [message]` | `bungeechat.command.global` | :heavy_check_mark: |
| [local](#local) | `/local [message]` | `bungeechat.command.local` | :x: |
| [localto](#localto) | `/localto <server> <message>` | `bungeechat.command.localto` | :heavy_check_mark: |
| [staffchat](#staffchat) | `/staffchat [message]` | `bungeechat.command.staffchat` | :heavy_check_mark: |
| [helpop](#helpop) | `/helpop <message>` | `bungeechat.command.helpop` | :heavy_check_mark: |
| [ignore](#ignore) | `/ignore list`<br>`/ignore <add\|remove> <player>` | `bungeechat.command.ignore` | :x: |
| [msg](#msg) | `/msg <player> <message>` | `bungeechat.command.msg`  | :heavy_check_mark: |
| [reply](#reply) | `/reply <message>` | `bungeechat.command.msg` | :heavy_check_mark: |
| [mute](#mute) | `/mute <player>` | `bungeechat.command.mute` | :heavy_check_mark: |
| [tempmute](#tempmute) | `/tempmute <player> <time>` | `bungeechat.command.tempmute` | :heavy_check_mark: |
| [unmute](#unmute) | `/unmute <player>` | `bungeechat.command.unmute` | :heavy_check_mark: |
| [vanish](#vanish) | `/bvanish` | `bungeechat.command.vanish` | :x: |
| [socialspy](#socialspy) | `/socialspy` | `bungeechat.command.socialspy`| :x: |
| [localspy](#localspy) | `/localspy` | `bungeechat.command.localspy` | :x: |
| [chatlock](#chatlock) | `/chatlock <local [world]\|global> [clear]` | `bungeechat.command.lockchat` | :heavy_check_mark: |
| [clearchat](#clearchat) | `/clearchat <local [world]\|global>` | `bungeechat.command.clearchat` | :heavy_check_mark: |

# Description

## bungeechat

This will simply tell you some basic information about Bungee Chat.

## reload

This will reload the bungeechat config. Reloading will properly reload the plugin. So enabling or disabling modules and then reloading does work!

## setprefix

This will change the prefix for a player. Not providing a prefix will remove it.

## setsuffix

This will change the suffix of a player. Not providing a suffix will remove it.

## modules

This command will show a list of enabled modules.

## alert

This will send a broadcast message to all players.

## global

Sends a message through the global chat.

Typing `/global` with no `message` parameter will toggle Global Chat as your default channel.

## local

Sends a message through the local chat.

Typing `/local` with no `message` parameter will toggle Local Chat as your default channel.


## localto

Sends a message through the local chat of the specified server.

## staffchat

Send messages to the staff chat.

Typing `/staffchat` with no `message` parameter will toggle Staff Chat as your default channel.

Requires `bungeechat.command.staffchat.view` to read Staff Chat messages.

## helpop

Send messages to the helpop chat.

Requires `bungeechat.command.helpop.view` to read HelpOp messages.

Editor's note: This could be used as a 'priority support' channel for donators.

## ignore

This will allow a player to ignore all messages from another player

## msg
## reply

Have private* conversations with other players!  
Reply will reply to the last player that sent you a private message.

*Important Note: Anyone with `socialspy` will be able to read your 'private' conversations

## mute

Muting a player will halt all messages from them.

## tempmute

Temporarily muting a player will stop all messages from them until the time is over.

## unmute

Unmuting a player will restor chat messages from the player.

## vanish

This will make the user invisable to other players.

## socialspy

Toggles Social Spy on or off. When it is on, you can see all private messages.

## localspy

Toggles Local Spy on or off. When it is on, you can see all local messages on all servers.

## chatlock

This will lock the chat and not permit any further messages until the chat is unlocked.

The `bungeechat.command.clearchat` permission may be required for the optional `clear` flag.  
The number of empty lines is configureable.

## clearchat

This command is best used in conjunction with `/chatlock` for important messages from the admins.
This will spam several empty lines to chat to ensure the chat box is empty.

You can adjust the number of lines in the config.