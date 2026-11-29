---
title: 'Add new room'
date: '19:44 29-11-2026'
---

Adding new room to home automation requires several different configuration and changes to automations.

### Configurations
* Add input boolean "... Away" (Helper)
* Add input boolean "... herätys - Musiccast sammutus" (Helper)
* Add input number "... Aamuvalaistus pituus" (Helper)
* Add group "Musiccast entities - ..." (Helper)
* Add input select "Musiccast sources - ..." (Helper)
* Add sensor "Configurations musiccast_on_heratys ..." (template.yaml)
* Add binary sensor "Herätys ... triggered" (template.yaml)
* Add binary sersor "Valoautomatiikka ... enabled (template.yaml)
* Add sensor  "Hämärrys ... aika" (template.yaml)
* Add sensor  "Herätys ... aika" (template.yaml)
* Add "customize" timestamp for hämärrrys (configuration.yaml)
* Add "customize" timestamp for herätys (configuration.yaml)

### Automations

* Add "When" to Herätys-automation (UI)
* Add "When" to Yöhämärrys-automation
* Add new room to "Turn on light"-step of "Yöajastin"
* Add new room to "Turn off light"-step of "Turn on everything"
* Add new room to "Turn off mediaplayer light"-step of "Turn off everything"