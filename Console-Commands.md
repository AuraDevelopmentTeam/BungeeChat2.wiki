## Console Commands

Here is a list of commands that can be run from the console.
Refer to the [Permissions](https://github.com/AuraDevelopmentTeam/BungeeChat2/wiki/Permissions) page for permission nodes and explanation of each command.

`(words)` = required parameter

`[words]` = optional parameter

_(Commands entered on the console do not require the slash)_

# Basic Commands

## Bungeechat

| command | Usage | Permission | Suggested Rank | Can be run from console |
| - | - | - | - | - |
| bungeechat | `/bungeechat` | None | Trusted Staff | :heavy_check_mark: |

This will simply tell you some basic information about Bungee Chat.

---
# Admin Commands
## Reload
| Command | Usage | Permission | Suggested Rank | Can be run from Console |
| - | - | - | - | - |
| reload | `/bungeechat reload` | `bungeechat.admin.reload` | Admin | :heavy_check_mark: |

This will reload the bungeechat config.

Editer's Note: It is suggested to only use `/bungeechat reload` while making small changes and restart the server once finished editing.
## setprefix
| Command | Usage | Permission | Suggested Rank |  Can be run from Console |
| - | - | - | - | - |
| setprefix | `/bungeechat setprefix (Player) [New Prefix]` | `bungeechat.command.setprefix` | Admin | :heavy_check_mark: |

This will change the prefix for a player.
## setsuffix
| Command | Usage | Permission | Suggested Rank |  Can be run from Console |
| - | - | - | - | - |
| setprefix | `/bungeechat setsuffix (player) [new suffix]` | `bungeechat.command.setsuffix` | Admin | :heavy_check_mark: |

This will change the suffix of a player.
## modules
| Command | Usage | Permission | Suggested Rank |  Can be run from Console |
| - | - | - | - | - |
| setprefix | `/bungeechat setprefix <` | `bungeechat.command.modules` | trusted staff | :heavy_check_mark: |

This command will show a list of enabled modules.
## alert
| Command | Usage | Permission | Suggested Rank |  Can be run from Console |
| - | - | - | - | - |
| alert | `/alert (message)` | `bungeechat.command.alert` | moderator | :heavy_check_mark: |

This will send a broadcast message to all players.
## global
| Command | Usage | Permission | Suggested Rank |  Can be run from Console |
| - | - | - | - | - |
| global | `/global [message]` | `bungeechat.command.global` | admin | :heavy_check_mark: |

Sends a message through the global chat.
## staffchat
| Command | Usage | Permission | Suggested Rank |  Can be run from Console |
| - | - | - | - | - |
| staffchat | `/staffchat [message]` | `bungeechat.command.staffchat` | staff | X |

Send messages to the staff chat.

Typing `/staffchat` with no `message` parameter will toggle StaffChat as your default channel.

Requires `bungeechat.command.staffchat.view` to read StaffChat messages.
## helpop
| Command | Usage | Permission | Suggested Rank |  Can be run from Console |
| - | - | - | - | - |
| helpop | `/helpop [message]` | `bungeechat.command.helpop` | Donator | :heavy_check_mark: |

Send messages to the helpop chat.

Requires `bungeechat.command.helpop.view` to read HelpOp messages.

Editor's note: This could be used as a 'priority support' channel for donators.
## ignore
| Command | Usage | Permission | Suggested Rank |  Can be run from Console |
| - | - | - | - | - |
| ignore | `/ignore (player)` | `bungeechat.command.ignore` | Donator | X |

This will allow a player to ignore all messages from another player
## msg
| Command | Usage | Permission | Suggested Rank |  Can be run from Console |
| - | - | - | - | - |
| msg | `//msg (player) (message)` | `bungeechat.command.msg` | Player | X |
| reply | `/reply (player) (message)` | | | |
Have private* conversations with other players!

*Important Note:  Anyone with `socialspy` will be able to read your 'private' conversations
## mute
| Command | Usage | Permission | Suggested Rank |  Can be run from Console |
| - | - | - | - | - |
| mute | `/mute (player)` | `bungeechat.command.mute` | moderator | :heavy_check_mark: |

Muting a player will halt all messages from them.
## tempmute
| Command | Usage | Permission | Suggested Rank |  Can be run from Console |
| - | - | - | - | - |
| tempmute | `/tempmute (player) (time)` | `bungeechat.command.tempmute` | Helper | :heavy_check_mark: |

Temporarily muting a player will stop all messages from them until the time is over.
## unmute
| Command | Usage | Permission | Suggested Rank |  Can be run from Console |
| - | - | - | - | - |
| unmute | `/unmute (player)` | `bungeechat.command.unmute` | Moderator | :heavy_check_mark: |

Unmuting a player will restor chat messages from the player.
## vanish
| Command | Usage | Permission | Suggested Rank |  Can be run from Console |
| - | - | - | - | - |
| vanish | `/bvanish` | `bungeechat.command.vanish` | moderator | X |

This will make the user invisable to other players.
## socialspy
| Command | Usage | Permission | Suggested Rank |  Can be run from Console |
| - | - | - | - | - |
| socialspy | `/socialspy` | `bungeechat.command.socialspy` | moderator | X |

Players with this permission will be able to see private messages.
## localspy
| Command | Usage | Permission | Suggested Rank |  Can be run from Console |
| - | - | - | - | - |
| localspy | `/localspy` | `bungeechat.command.localspy` | moderator | :heavy_check_mark: |

## chatlock
| Command | Usage | Permission | Suggested Rank |  Can be run from Console |
| - | - | - | - | - |
| chatlock | `/chatlock (local|global) [clear]` | `bungeechat.command.lockchat` | admin | :heavy_check_mark: |

This will lock the chat and not permit any further messages until the chat is unlocked.

The `bungeechat.command.clearchat` permission may be required for the optional `clear` flag.
The number of empty lines is configureable.
## clearchat
| Command | Usage | Permission | Suggested Rank |  Can be run from Console |
| - | - | - | - | - |
| clearchat | `/clearchat (local|global)` | `bungeechat.command.clearchat` | admin | :heavy_check_mark: |

This command is best used in conjunction with `/chatlock` for important messages from the admins.
This will spam several empty lines to chat to ensure the chat box is empty.

You can adjust the number of lines in the config.

---
# Other Permissions
## checkversion
| Permission | Suggested Rank |
| - | - |
| `bungeechat.command.test` | admin |

Anyone with this permission will be alerted when a new version of Bungee Chat is available.
## staffchat view
| Permission | Suggested Rank |
| - | - |
| `bungeechat.command.staffchat.view` | staff |

Anyone with this permission will be able to see conversation from the staff chat.
## helpop view
| Permission | Suggested Rank |
| - | - |
| `bungeechat.command.helpop.view` | moderator |

Anyone with this permission will be able to see conversation from the staff chat.
## vanish view
| Permission | Suggested Rank |
| - | - |
| `bungeechat.command.vanish.view` | admin |

Anyone with this permission will be able to see others in vanish mode.