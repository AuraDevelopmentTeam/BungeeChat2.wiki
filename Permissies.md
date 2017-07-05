## Hoe stel je permissies in

Als je geen plugin geïnstalleerd hebt die de permissies regelt, kun je de permissies toevoegen door je `config.yml` van je BungeeCord-server aan te passen. Je vindt hierin een `permissions`-sectie en een `groups`-sectie. De zogenoemde `default`-groep weergegeven onder de `permissions`-sectie is de groep die aan alle spelers gegeven wordt aan iedere speler die geen specifieke groep heeft gekregen in de `groups`-sectie. Je moet simpelweg de permissies die je wilt gegeven toevoegen aan de lijst. Hetzelfde geldt voor andere groepen. Je kunt groepen aanmaken door een nieuwe sleutel toe te voegen in de `permissions`-sectie en deze te noemen naar de groep die jij wilt. Als je dit hebt gedaan, moet je simpelweg de speler toevoegen aan de groep door zijn gebruikersnaam toe te voegen onder de `groups`-sectie als een sleutel met de groep als waarde als een lijst (zoals bij de permissies in de `permissions`-sectie).

Als je echter wel een plugin hebt geïnstalleerd die de permissies regelt, moet je de instructies van deze plugin volgen om permissies toe te voegen aan groepen of gebruikers. Voorbeelden van dit soort plugins zijn: [LuckPerms](https://www.spigotmc.org/resources/luckperms-an-advanced-permissions-plugin.28140/), [BungeePerms](https://www.spigotmc.org/resources/bungeeperms.25/) & [PowerfulPerms](https://www.spigotmc.org/resources/powerfulperms.8143/).

## Lijst met permissies van Bungee Chat 2

### Administratieve Commandos

| Permissie | Beschrijving |
|---|---|
|`bungeechat.admin.reload` | Geeft permissie tot het `/bungeechat reload` commando.|
|`bungeechat.admin.setprefix` | Geeft permissie tot het `/bungeechat setprefix` commando.|
|`bungeechat.admin.setsuffix` | Geeft permissie tot het `/bungeechat setsuffix` commando.| 
| `bungeechat.admin.checkversion` | Alle spelers met deze permissie krijgen een notificatie wanneer er een update beschikbaar is. |
| `bungeechat.admin.modules` | Geeft permissie tot het `/bungeechat modules` commando. |

### Normale Commandos

| Permissie | Beschrijving |
|---|---|
|`bungeechat.command.alert` | Geeft permissie tot het `/alert` commando.|  
|`bungeechat.command.global` | Geeft permissie tot het `/global` commando.|  
|`bungeechat.command.global.toggle` |  Geeft permissie tot het toggelen van Global Chat door gebruik te maken van het `/global` commando.|  
|`bungeechat.command.staffchat` | Geeft permissie tot het `/staffchat` commando.|   
|`bungeechat.command.staffchat.view` | Geeft permissie tot het zien van StaffChat-berichten. |  
|`bungeechat.command.helpop` | Geeft permissie tot het `/helpop` commando.|  
|`bungeechat.command.helpop.view` | Geeft permissie tot het zien van HelpOp-berichten.|  
|`bungeechat.command.ignore` | Geeft permissie tot het `/ignore` commando.|  
|`bungeechat.command.msg` | Geeft permissie tot het `/msg` and `/reply` commando.|  
|`bungeechat.command.toggle` | Geeft permissie tot het `/msgtoggle` commando.|  
|`bungeechat.command.mute` | Geeft permissie tot het `/mute` commando.|  
|`bungeechat.command.tempmute` | Geeft permissie tot het `/tempmute` commando.|  
|`bungeechat.command.unmute` | Geeft permissie tot het `/unmute` commando.|
|`bungeechat.command.vanish` | Geeft permissie tot het `/bvanish` commando.|  
|`bungeechat.command.vanish.view` | Staat de gebruiker toe om 'verborgen' spelers te zien.|
|`bungeechat.command.socialspy` | Geeft permissie tot het `/socialspy` commando.|  
|`bungeechat.command.localspy` | Geeft permissie tot het `/localspy` commando.|  
|`bungeechat.command.chatlock` | Geeft permissie tot het `/lockchat` commando.|  
| `bungeechat.command.clearchat` | Geeft permissie tot het `/clearchat` commando. |


### Evenementen

| Permissie | Beschrijving |
|---|---|
|`bungeechat.message.join` | Indien gegeven aan een speler, zal de server een bericht weergeven als hij of zij inlogt.|  
|`bungeechat.message.leave` | Indien gegeven aan een speler, zal de server een bericht weergeven als hij of zij uitlogt.|   
|`bungeechat.message.switch` | Indien gegeven aan een speler, zal de server een bericht weergeven als hij of zij van server veranderd.|  

### Chat

| Permissie | Beschrijving |
|---|---|
|`bungeechat.chat.colors` | Geeft permissie voor het gebruik van kleurcodes in chat.|  
|`bungeechat.chat.bypass.antiadvertisement` | Staat gebruikers toe om het  Anti-Advertisement-Filter te omzeilen.|  
|`bungeechat.chat.bypass.antiswear` | Staat gebruikers toe om het  Anti-Swear-Filter te omzeilen.|  
|`bungeechat.chat.bypass.antiduplicate` | Staat gebruikers toe om het  Anti-Duplicate-Filter te omzeilen.|
|`bungeechat.chat.bypass.toggle` | Staat gebruikers toe om berichten te sturen, zelfs al heeft die persoon berichten uit staan.|  
|`bungeechat.chat.bypass.chatlock` | Staat gebruikers toe om te praten als de chat vergrendeld is.|
|`bungeechat.chat.bypass.ignore` | Staat gebruikers toe om tegen iemand te praten, zelfs al negeert deze persoon jou.|
|`bungeechat.chat.tabcomplete` | Staat gebruikers toe om namen af te maken door op tab te drukken.|
 