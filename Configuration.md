```config.yml```

```Version: 10.0```

Please do not change anything here without having a deeper understanding}
Please keep in mind all defined aliases in this ```config.yml``` will block MC command on the local server nodes
```yaml
Settings:
  Modules:
```
The header, any functionality of BC is grouped into modules, which  can generally be enabled or disabled


<h2>Alert</h2>

```yaml
  Alert:
      enabled: true
      aliases:
        - broadcast
        - bc
        - balert
        - bbc
```
**added in version:** x.x (config version x.x) \
**needed permission:**
```bungeechat.command.alert``` for execution\
_An alert is a message broadcasted to any connected node, almost same function as bungee vanilla style alerting. Aliases for executing the command can be defined._


<h2>AntiAdvertising</h2>

```yaml
    AntiAdvertising:
      enabled: true
      whitelisted:
        - www.google.com
```
**added in version:** x.x (config version x.x) \
**needed permission:**
```bungeechat.chat.bypass.antiadvertisement```	for bypassing\
_Any type of chat will be checked for certain patterns and filtered out if tested positive against advertisement.\
Exceptions can be defined with the option ```Whitelisted```._\

<h2>AntiDuplication</h2>

```yaml
    AntiDuplication:
      enabled: true
      checkPastMessages: 5
```
**added in version:** x.x (config version x.x) \
**needed permission:**
```bungeechat.chat.bypass.antiduplicate```	for bypassing\
_Any type of chatmessages will be checked if it has been repeated within the it has ```checkPastMessages``` defined amount of last messages by the same user._
<h2>AntiSwear</h2>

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
**added in version:** x.x (config version x.x) \
**needed permission:**
```bungeechat.chat.bypass.antiswear``` for bypassing\
_Any type of chat will be checked for excluded words and filtered out if tested positive against the excluded-words- list  defined by the option ```messages:```  \
The  procedures ```freeMatching``` ```leetSpeak``` ```ignoreSpaces``` ```ignoreDuplicateLetters``` can be enabled to detect those unwanted words sligthly changed.\
More details about text patterns research can be found <a href=''>here</a>_
<h2>AutoBroadcast</h2>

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
_The plugin broadcasts messages defined under ```messages:```automatically in a frequency defined by ```interval:``` in seconds\
The order of the broadcasted messages can be defined for successive or random rotation with ```random:```
<h2>ChatLock</h2>

```yaml
    ChatLock:
      enabled: true
      emptyLinesOnClear: 20
      aliases:
        - lockchat
```
**added in version:** x.x (config version x.x) \
**needed permission:**
```bungeechat.command.chatlock```	for execution\
_description_
<h2>ChatLogging</h2>

```yaml
    ChatLogging:
      enabled: true
      privateMessages: true
      console: true
      file: true
      logFile: "logs/%year%-%month%-%day%-chat.log"
```
**added in version:** x.x (config version x.x) \
_description_
<h2>ClearChat</h2>

```yaml
    ClearChat:
      enabled: true
      emptyLines: 20
      aliases:
        - cc
        - chatclear
```
**added in version:** x.x (config version x.x) \
_description_
<h2>GlobalChat</h2>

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
**added in version:** x.x (config version x.x) \
**needed permission:**
bungeechat._<br>
_description_
<h2>HelpOp</h2>

```yaml
    HelpOp:
      enabled: true
      aliases:
        - ahelp
        - helpme
```
**added in version:** x.x (config version x.x) \
_description_
<h2>Ignoring</h2>

```yaml
    Ignoring:
      enabled: true
      aliases: []
```
_description_
<h2>JoinMessage</h2>

```yaml
    JoinMessage:
      enabled: true
```
_description_
<h2>LeaveMessage</h2>

```yaml
    LeaveMessage:
      enabled: true
```
_description_
<h2>LocalChat</h2>

```yaml
    LocalChat:
      enabled: true
      passToClientServer: false
```
_description_
<h2>Messenger</h2>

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
<h2>MOTD</h2>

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
<h2>Muting</h2>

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
```
**added in version:** x.x (config version x.x) \
**needed permission:**
bungeechat.<br>
_description_
<h2>ServerSwitchMessages</h2>

```YAML
    ServerSwitchMessages:
      enabled: true
```
**added in version:** x.x (config version x.x) \
**needed permission:**
bungeechat.<br>
_description_
<h2>Spy</h2>

```yaml
    Spy:
      enabled: true
      aliases:
        socialspy:
        - sspy
        localspy:
        - lspy
```
_description_
<h2>StaffChat</h2>

```yaml
    StaffChat:
      enabled: true
      passToClientServer: false
      aliases:
        - sc
        - s
        - schat
```
**added in version:** x.x (config version x.x) \
**needed permission:**
bungeechat.<br>
_description_
<h2>TabCompletion</h2>

```yaml
    TabCompletion:
      enabled: true
```
_description_
<h2>Vanish</h2>

```yaml
    Vanish:
      enabled: true
      aliases:
        - bhide```
```
**added in version:** x.x (config version x.x) \
**needed permission:**
bungeechat.<br>
_description_
<h2>VersionChecker</h2>

```yaml
    VersionChecker:
      enabled: true
      checkOnAdminLogin: true
```
_description_
<h2>WelcomeMessage</h2>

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
<h2>PermissionsManager</h2>

```yaml
  PermissionsManager:
    defaultPrefix: "&7[Member]"
    defaultSuffix: "&r"
```
_description