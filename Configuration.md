```config.yml```

```Version: 10.0```

Please do not change anything here without having a deeper understanding<br> 
Please keep in mind all defined aliases in this ```config.yml``` will block MC command on the local server nodes
```yaml
Settings:
   Modules:
```
The header, any functionality of BC is grouped into modules, which  can generally be enabled or disabled



```yaml
    Alert:
      enabled: true
      aliases:
        - broadcast
        - bc
        - balert
        - bbc
```
**needed permission:**
```bungeechat.command.alert``` for execution<br>
_An alert is a message broadcasted to any connected node, almost same function as bungee vanilla style alerting. Aliases for executing the command can be defined._



```yaml
    AntiAdvertising:
      enabled: true
      whitelisted:
        - www.google.com
```
**needed permission:**
```bungeechat.chat.bypass.antiadvertisement```	for bypassing.<br>
_Any type of chat will be checked for certain patterns and filtered out if tested positive._

```yaml
    AntiDuplication:
      enabled: true
      checkPastMessages: 5
```
**needed permission:**
```bungeechat.chat.bypass.antiduplicate```	for bypassing.<br>
```yaml
    AntiSwear:
      enabled: true
      freeMatching: false
      leetSpeak: false
      ignoreSpaces: false
      ignoreDuplicateLetters: false
      words:
        - fuck
        - kut
        - tyfus
      replacement: "****"
```
_**needed permission:**
```bungeechat.```<br>
description
```yaml
    AutoBroadcast:
      enabled: false
      random: false
      interval: 20
      messages:
       - "Message 1"
       - "Message 2\nwith newline!"
       - "&6Message 3 &lwith &4colors &band &r&0Formats &mtoo!"
```
_description_
```yaml
    ChatLock:
      enabled: true
      emptyLinesOnClear: 20
      aliases:
        - lockchat
```
_description_
```yaml
    ChatLogging:
      enabled: true
      privateMessages: true
      console: true
      file: true
      logFile: "logs/%year%-%month%-%day%-chat.log"
```
_description_
```yaml
    ClearChat:
      enabled: true
      emptyLines: 20
      aliases:
        - cc
        - chatclear
```
_description_
```yaml
    GlobalChat:
      enabled: true
      passToClientServer: false
      aliases:
        - g
      default: false
      symbol:
        enabled: false
        symbol: "!"
      serverList:
        enabled: false
        list:
          - Hub1
          - Hub2
          - Hub3
```
_**needed permission:**
bungeechat._<br>
description
```yaml
    HelpOp:
      enabled: true
      aliases:
        - ahelp
        - helpme
```
_description_
```yaml
    Ignoring:
      enabled: true
      aliases: []
```
_description_
```yaml
    JoinMessage:
      enabled: true
```
_description_
```yaml
    LeaveMessage:
      enabled: true
```
_description_
```yaml
    LocalChat:
      enabled: true
      passToClientServer: false
```
_description_
```yaml
    Messenger:
      enabled: true
      filterMessages: false
      aliases:
        message:
          - msg
          - tell
          - m
          - w
          - whisper
        reply:
          - r
        msgtoggle:
          - mtoggle
```
_description_
```yaml
    MOTD:
      enabled: true
      message:
        - "This is line 1"
        - "This is line 2"
        - "Placeholders do work in here %name%"
        - "&6Color&4codes &land &r&0Formats &mtoo!"
```
_description_
```yaml
    Muting:
      enabled: true
      aliases:
        mute:
          - silence
        unmute:
          - unsilence
        tempmute:
          - tempsilence
      blockedcommands:
        - message
        - msg
        - whisper
        - m
        - tell
        - t
        - w
        - global
        - g
        - reply
        - r
      ignoreBukkitLocalChat: false
      disableWithOtherMutePlugins: true
```yaml
_**needed permission:**
bungeechat._<br>
description
```
    ServerSwitchMessages:
      enabled: true
```yaml
_**needed permission:**
bungeechat._<br>
description
```
    Spy:
      enabled: true
      aliases:
        socialspy:
        - sspy
        localspy:
        - lspy
```
_description_
```yaml
    StaffChat:
      enabled: true
      passToClientServer: false
      aliases:
        - sc
        - s
        - schat
```
_**needed permission:**
bungeechat._<br>
description
```yaml
    TabCompletion:
      enabled: true
```
_description_
```yaml
    Vanish:
      enabled: true
      aliases:
        - bhide```
```
_**needed permission:**
bungeechat._<br>
description
```yaml
    VersionChecker:
      enabled: true
      checkOnAdminLogin: true
```
_description_
```yaml
    WelcomeMessage:
      enabled: true
      message:
        - "This is line 1"
        - "This is line 2"
        - "Placeholders do work in here %name%"
        - "&6Color&4codes &land &r&0Formats &mtoo!"
```
_description_
```yaml
  PermissionsManager:
    defaultPrefix: "&7[Member]"
    defaultSuffix: "&r"
```
_description_
    