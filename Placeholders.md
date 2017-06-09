## How placeholders work
Placeholders are strings that you can add into the message to say where for example a username or server name has to come. An example of a message with a placeholder is `The player is on the %sender_name% server.`. In this message, the `%sender_name%` will be replaced with the name of the server where the player currently is on.

## List of placeholders for Bungee Chat 2

**Time Related Placeholders:**

`%timestamp%` - Returns the current timestamp as `yyyy/MM/dd HH:mm:ss`.  
`%time%`- Returns the the current timestamp as `HH:mm:ss`.  
`%short_time%` - Returns the current timestamp as `HH:mm`.  
`%date%` - Returns the the current date as `yyyy/MM/dd`.  
`%day%` - Returns the current day (of the month) as `dd`.  
`%month%` - Returns the current month as `MM`.  
`%year%` - Returns the current year as `yyyy`.  

**Single Player Placeholders:**

`%name%` - Returns the name of the player.  
`%displayname%` - Returns the displayname of the player.  
`%prefix%` - Returns the prefix of the player.  
`%suffix%` - Returns the suffix of the player.  
`%ping%` - Returns the current ping in ms of the player.  
`%uuid%` - Returns the UUID of the player.  
`%servername%` - Returns the name of the server that the player is on.  
`%serverip%` - Returns the IP of the server that the player is on.  
`%muted_until%` - Returns the time that a player still is muted (if he or she is muted).

