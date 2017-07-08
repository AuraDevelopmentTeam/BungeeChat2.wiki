Plaatsvervangers zijn stukjes tekst die je aan een bericht kan toevoegen om bijvoorbeeld de gebruikersnaam en servernaam er aan toe te voegen. Een voorbeeld van een bericht met een plaatsvervanger is: `De speler is in %sender_servername%.`.
In dit bericht wordt `%sender_servername%` vervangen door de naam van de server waar de speler zich op dat moment op bevindt.

## Lijst van plaatsvervangers voor Bungee Chat 2

**Tijd gerelateerde plaatsvervangers:**

`%timestamp%` - Geeft de huidige datum + tijd terug in het `yyyy/MM/dd HH:mm:ss` formaat.  
`%time%`- Geeft de huidige tijd terug in het `HH:mm:ss` formaat.  
`%short_time%` - Geeft de huidige tijd terug in het `HH:mm` formaat.  
`%date%` - Geeft de huidige datum terug in het volgende formaat `yyyy/MM/dd`.  
`%day%` - Geeft de huidige dag (van de maand) terug in het `dd` formaat.  
`%month%` - Geeft de maand terug in het `MM` formaat.  
`%year%` - Geeft het jaar terug in het `yyyy` formaat.  

**Single-Player-Bericht Plaatsvervangers:**

`%name%` - Geeft de naam van de speler terug. 
`%displayname%` - Geeft de huidige displaynaam van de speler terug.  
`%fullname%` - geeft de volgende plaatsvervangers terug `%prefix%%name%%suffix%`.  
`%prefix%` - Geeft de prefix van de speler terug.  
`%suffix%` - Geeft de suffix van de speler terug.  
`%ping%` - Geeft de huidige ping van de speler terug.  
`%uuid%` - Geeft de UUID van de speler terug.  
`%servername%` - Geeft de naam van de server terug waar de speler zich op bevind.  
`%serverip%` - Geeft het ip van de server terug waar de speler zich op bevind.  
`%muted_until%` - Geeft de tijd terug tot wanneer de speler gemute is (als hij of zij gemute is).  
`%server_online%` - Geeft de hoeveelheid spelers die online zijn op de server van de speler.

**Multi-Player-Bericht Plaatsvervangers:**

`%sender_name%` - Geeft de naam van de speler die het bericht heeft verzonden terug.  
`%sender_displayname%` - Geeft de huidige displaynaam van de speler die het bericht heeft verzonden terug.   
`%sender_fullname%` - Geeft de volgende plaatsvervangers terug `%sender_prefix%%sender_name%%sender_suffix%`.   
`%sender_prefix%` - Geeft de prefix van de speler die het bericht heeft verzonden terug.  
`%sender_suffix%` - Geeft de suffix van de speler die het bericht heeft verzonden terug.    
`%sender_ping%` - Geeft de huidige ping van de speler die het bericht heeft verzonden terug.  
`%sender_uuid%` - Geeft de UUID van de speler die het bericht heeft verzonden terug.  
`%sender_servername%` - Geeft de naam van de server terug waar de speler die het bericht heeft verzonden zich op bevind.  
`%sender_serverip%` - Geeft het ip van de server terug waar de speler die het bericht heeft verzonden zich op bevind.  
`%sender_muted_until%` - Geeft de tijd terug tot wanneer de speler gemute is (als hij of zij gemute is).  
`%sender_server_online%` - Geeft de hoeveelheid spelers die online zijn op de server van de zender.

`%target_name%` - Geeft de naam van de persoon terug.  
`%target_displayname%` - Geeft de huidige displaynaam van de persoon terug.  
`%target_fullname%` - Geeft de volgende plaatsvervangers terug `%target_prefix%%target_name%%target_suffix%`.  
`%target_prefix%` - Geeft de prefix van de persoon terug.  
`%target_suffix%` - Geeft de suffix van de persoon terug.  
`%target_ping%` - Geeft de huidige ping van de persoon terug in ms.  
`%target_uuid%` - Geeft de UUID van de persoon terug.  
`%target_servername%` - Geeft de naam van de server terug waar de persoon mee verbonden is.  
`%target_serverip%` - Geeft het ip van de server terug waar de persoon zich op bevind.  
`%target_muted_until%` - Geeft de tijd terug tot wanneer iemand gemute is (als hij of zij gemute is).  
`%target_server_online%` - Geeft de hoeveelheid spelers die online zijn op de server van het doelwit.

**Andere Plaatsvervangers:**

`%message%` - Geeft het gestuurde bericht terug. (Alleen Formats!)  
`%command%` - Geeft het uitgevoerde command terug in het correcte formaat.  
`%channel%` - Geeft de channel dat een bericht in is verstuurd, werkt alleen voor logfiles.  
`%network_online%` - Geeft de hoeveelheid spelers die online zijn op je netwerk.
