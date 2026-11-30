---
title: 'Add new room'
date: '19:44 29-11-2026'
---

Adding new room to home automation requires several different configuration and changes to automations.

1. Create "Area"
2. Add Musiccast player
3. Rename Musiccast entity to follow standard player pattern
4. Add group "Musiccast entities - ..." (Helper)
5. Add input select "Musiccast sources - ..." (Helper)
6. Add input boolean "... herätys - Musiccast sammutus" (Helper)
7. Add group "Hue entity - ..." (Helper)
8. Add input boolean "... Away" (Helper)
10. Add input number "... Aamuvalaistus pituus" (Helper)
11. Add sensor  "Hämärrys ... aika" (template.yaml)
12. Add sensor  "Herätys ... aika" (template.yaml)
13. Add sensor "Configurations musiccast_on_heratys ..." (template.yaml)
14. Add binary sensor "Herätys ... triggered" (template.yaml)
15. Add binary sersor "Valoautomatiikka ... enabled (template.yaml)
16. Add "customize" timestamp for hämärrrys (configuration.yaml)
17. Add "customize" timestamp for herätys (configuration.yaml)
18. Add "When" to Herätys-automation (UI)
19. Add "When" to Yöhämärrys-automation
20. Add new room to "Turn on light"-step of "Yöajastin"
21. Add new room to "Turn off light"-step of "Turn on everything"
22. Add new room to "Turn off mediaplayer light"-step of "Turn off everything"