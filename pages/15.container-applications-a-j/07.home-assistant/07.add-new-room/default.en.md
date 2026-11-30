---
title: 'Add new room'
date: '19:44 29-11-2026'
---

Adding new room to home automation requires several different configuration and changes to automations.

1. Create "Area"
2. Rename Musiccast entity to follow standard player pattern
3. Add group "Musiccast entities - ..." (Helper)
4. Add input select "Musiccast sources - ..." (Helper)
5. Add group "Hue entity - ..." (Helper)
6. Add input boolean "... Away" (Helper)
7. Add input boolean "... herätys - Musiccast sammutus" (Helper)
8. Add input number "... Aamuvalaistus pituus" (Helper)
9. Add sensor  "Hämärrys ... aika" (template.yaml)
10. Add sensor  "Herätys ... aika" (template.yaml)
11. Add sensor "Configurations musiccast_on_heratys ..." (template.yaml)
12. Add binary sensor "Herätys ... triggered" (template.yaml)
13. Add binary sersor "Valoautomatiikka ... enabled (template.yaml)
14. Add "customize" timestamp for hämärrrys (configuration.yaml)
15. Add "customize" timestamp for herätys (configuration.yaml)
16. Add "When" to Herätys-automation (UI)
17. Add "When" to Yöhämärrys-automation
18. Add new room to "Turn on light"-step of "Yöajastin"
19. Add new room to "Turn off light"-step of "Turn on everything"
20. Add new room to "Turn off mediaplayer light"-step of "Turn off everything"