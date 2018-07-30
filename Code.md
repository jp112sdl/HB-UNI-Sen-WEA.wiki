Um den Sketch flashen zu können werden zunächst folgende **Bibliotheken** in der Arduino IDE benötigt:
- [AskSinPP](https://github.com/pa-pa/AskSinPP) (master)
  - [EnableInterrupt](https://github.com/GreyGnome/EnableInterrupt)
- [BME280](https://github.com/finitespace/BME280) Temperatur / Feuchte / Luftdruck
- _[BH1750](https://github.com/claws/BH1750) Helligkeitsensor (nach Möglichkeit den MAX44009 Sensor einsetzen, dieser hat einen wesentlich größeren Messbereich und benötigt keine zusätzliche Lib)_

**Hinweis:**<br>
Der Haupt-Sketch 
 - [HB-UNI-Sen-WEA.ino](https://raw.githubusercontent.com/jp112sdl/HB-UNI-Sen-WEA/master/HB-UNI-Sen-WEA.ino) 

und die beiden Dateien für die AS3935-Unterstützung:
  - [PWFusion_AS3935.cpp](https://raw.githubusercontent.com/jp112sdl/HB-UNI-Sen-WEA/master/PWFusion_AS3935.cpp) 
  - [PWFusion_AS3935.h](https://raw.githubusercontent.com/jp112sdl/HB-UNI-Sen-WEA/master/PWFusion_AS3935.h)

müssen **gemeinsam in einem Verzeichnis** liegen.

***

Folgende individuelle Anpassungen können definiert werden:

### #define Anpassungen / Bedeutung
| define | Bedeutung |
|----------|:-------------|
USE_OTA_BOOTLOADER | bei Verwendung des [OTA-Bootloaders](https://github.com/pa-pa/AskSinPP/tree/master/bootloader/avr)
NDEBUG | Deaktivieren jeglicher serieller Debug-Ausgaben
NSENSORS | es werden nur Fake-Werte generiert (zum Testen mit der CCU ohne angeschlossene Sensoren)
USE_MAX44009 | Helligkeitssensor MAX44009 wird verwendet
USE_BH1750 | Helligkeitssensor MAX44009 wird verwendet
USE_RAINDETECTOR_STALLBIZ | als Regendetektor wird die Platine von stall.biz verwendet
RAINDETECTOR_STALLBIZ_SENS_PIN | Mess-Pin _default: A3_
RAINDETECTOR_STALLBIZ_CRG_PIN | Lade-Pin des Kondensators _default: 4_
RAINDETECTOR_STALLBIZ_HEAT_PIN | Heizung _default: 9_
RAINDETECTOR_STALLBIZ_RAIN_HI_THRESHOLD | analoger Messwert, Grenzwert für Regen ab überschreiten von _default: 750_
RAINDETECTOR_STALLBIZ_RAIN_LO_THRESHOLD | analoger Messwert, Grenzwert für Regen bis unterschreiten von _default: 500_
RAINDETECTOR_STALLBIZ_HEAT_HI_THRESHOLD | analoger Messwert, Grenzwert für Heizungsabschaltung ab überschreiten von _default: 500_
RAINDETECTOR_STALLBIZ_HEAT_LO_THRESHOLD | analoger Messwert, Grenzwert für Heizungsabschaltung bis unterschreiten von _default: 400_
RAINDETECTOR_PIN | Eingangs-Pin, wenn anderer Regendetektor verwendet wird _default: 9_
RAINDETECTOR_PIN_LEVEL_ON_RAIN | Pin-Level bei Regenerkennung _default: LOW_
RAINDETECTOR_CHECK_INTERVAL | Intervall der Regenerkennungsprüfung in Sekunden _default: 5_
WINDDIRECTION_PIN| analoger Eingangs-Pin für die Windrichtungsmessung _default: A2_
WINDSPEEDCOUNTER_PIN | Windmesser Impulseingang-Pin _default: 5_
RAINQUANTITYCOUNTER_PIN | Regenmengenmesser Impulseingang-Pin _default: 6_
CONFIG_BUTTON_PIN | Pin des Anlerntasters _default: 8_
AS3935_IRQ_PIN | Eingans-Pin des IRQ-Pins vom Blitzdetektor _default: 3_
AS3935_CS_PIN | Ausgangs-Pin ChipSelect des Blitzdetektors _default: 7_
BH1750_BRIGHTNESS_FACTOR | Faktor bei Verwendung des BH1750 lt. Datenblatt _default: 1.2_ 
WINDSPEED_MEASUREINTERVAL_SECONDS | Messintervall für Böen-Erkennung in Sekunden _default: 5_
WINDDIR_TOLERANCE | kleinste Abweichung zwischen 2 Analogwerten, (geteilt durch 2) - 1  _default: 3_

### Windrichtungsanzeiger
Array mit den analogen Messwerten für den Windrichtungs-Zirkel, wie sie beim [Abgleich des Windrichtungsanzeigers](Abgleich_Windrichtungsanzeiger) ermittelt wurden:<br>
`const uint16_t WINDDIRS[] = { 33 , 71, 51 , 111, 93, 317, 292 , 781, 544, 650, 180, 197, 183, 703, 40 , 41 };`