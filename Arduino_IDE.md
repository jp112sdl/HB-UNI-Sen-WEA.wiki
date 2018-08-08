Um den Sketch flashen zu können werden zunächst folgende **Bibliotheken** in der Arduino IDE benötigt:
- [AskSinPP](https://github.com/pa-pa/AskSinPP) (master)
  - [EnableInterrupt](https://github.com/GreyGnome/EnableInterrupt)
  - [Low-Power](https://github.com/rocketscream/Low-Power)
- [BME280](https://github.com/finitespace/BME280) Temperatur / Feuchte / Luftdruck

***

Desweiteren ist die **Boardunterstützung "Arduino AVR Boards" in der Version 1.6.207** erforderlich.<br>
Um diese zu erhalten, ist folgende URL in die zusätzlichen Boardverwalter-URLs hinzuzufügen<br>("Einstellungen->Zusätzliche Boardverwalter-URLs:"):<br>
`https://downloads.arduino.cc/packages/package_avr_3.6.0_index.json`


Anschließend kann über das Menü "Werkzeuge->Board->Boardverwalter..." auf die Version aktualisiert werden.<br>
![ArduinoBoardverwaltung](https://raw.githubusercontent.com/jp112sdl/HB-UNI-Sen-WEA/master/Images/Arduino_Boardverwaltung.png)