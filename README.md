# Kippi-Firmware

Fertige Firmware für Kippi, den Desk Buddy auf dem Waveshare ESP32-C6-Touch-LCD-1.47.

| Datei | Wofür |
| --- | --- |
| `version.txt` | Aktuelle Version, Größe und Neuigkeiten. Hier sieht Kippi nach, ob es etwas Neues gibt. |
| `versionen/<Nummer>/kippi-firmware.bin` | Erstes Aufspielen per Kabel, zum Beispiel mit [esptool-js](https://espressif.github.io/esptool-js/) an Adresse `0x0`. Löscht WLAN und Einstellungen. |
| `versionen/<Nummer>/kippi-update.bin` | Lädt Kippi selbst über WLAN, wenn du auf der Update-Seite auf „Installieren“ tippst. |
