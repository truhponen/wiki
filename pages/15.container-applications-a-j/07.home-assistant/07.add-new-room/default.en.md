---
title: 'Add new room'
date: '19:44 29-11-2026'
---

Adding new room to home automation requires several different configuration and changes to automations.

### Configurations
* Add input boolean "Away" (UI)
* Add input boolean "Musiccast sammutus"
* Add input number "Aamuvalaistus pituus"
* Add binary sensor "Herätys ... triggered" (only config file)
* Add binary sersor "Valoautomatiikka ... enabled (only config file)
* Add sensor  "Hämärrys ... aika" (only config file)
* Add sensor  "Herätys ... aika" (only config file)

### Automations

* Add "When" to Herätys-automation (UI)
* Add "When" to Yöhämärrys-automation
* Add new room to "Turn on light"-step of "Yöajastin"
* Add new room to "Turn off light"-step of "Turn on everything"
* Add new room to "Turn off mediaplayer light"-step of "Turn off everything"