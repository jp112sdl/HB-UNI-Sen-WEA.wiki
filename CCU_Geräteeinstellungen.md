![einstellungen](https://github.com/jp112sdl/HB-UNI-Sen-WEA/blob/master/Images/CCU_Einstellungen.png)

| Einstellung | Bedeutung |
|----------|:-------------|
Sendeintervall | Zeitabstand, in der die Werte übertragen werden sollen.<br> _Achtung: Zeiten < 30 Sekunden sind nicht dauerhaft einzusetzen und dienen nur der Inbetriebnahme/Debug. Aufgrund der Telegrammlänge kommt es sonst zu Kommunikationsstörungen mit anderen HomeMatic-Geräten_
Höhe über NN | Höhe über dem Meeresspiegel - dient zur genauen Berechnung des Luftdrucks
Max. Sendeversuche | Anzahl der Sendeversuch bei bidirektionalen Meldungen (Böen, Regenerkennung).<br>_Die Werteübertragung erfolgt sonst standardmäßig "quittungslos" per Broadcast_
Anemometer Radius | Abstand zwischen Mitte Achse und Mitte Becher _(bereits ermittelte Kalibrierungsdaten sind [hier](https://github.com/jp112sdl/HB-UNI-Sen-WEA/wiki/Kalibrierungsdaten_Sensoren) zu finden.)_
Anemometer Kalibrierungsfaktor | Multiplikator, um den eigenen Windwiderstand auszugleichen _(bereits ermittelte Kalibrierungsdaten sind [hier](https://github.com/jp112sdl/HB-UNI-Sen-WEA/wiki/Kalibrierungsdaten_Sensoren) zu finden.)_
Blitzdetektor Kapazität | Kapazitätsangabe der besten Abstimmung auf 500kHz
Blitzdetektor Störererkennung | nützlich zum Debuggen: DISTURBER werden seriell ausgegeben; hat keine Auswirkung auf die Blitzerkennung
Blitzdetektor MinStrikes | (0) oder siehe [AS3935 Doku](https://github.com/jp112sdl/HB-UNI-Sen-WEA/raw/master/docs/AS3935.pdf) Seite 35
Blitzdetektor Watchdog Threshold| (2) oder siehe [AS3935 Doku](https://github.com/jp112sdl/HB-UNI-Sen-WEA/raw/master/docs/AS3935.pdf) Seiten 29-32
Blitzdetektor NoiseFloorLevel| (2) oder siehe [AS3935 Doku](https://github.com/jp112sdl/HB-UNI-Sen-WEA/raw/master/docs/AS3935.pdf) Seite 30
Blitzdetektor SpikeRejection| (2) oder siehe [AS3935 Doku](https://github.com/jp112sdl/HB-UNI-Sen-WEA/raw/master/docs/AS3935.pdf) Seiten 29-32
zusätzliche Benachrichtigung bei Böen über | wird die eingestelle Böengeschwindigkeit überschritten, werden unmittelbar die Daten gesendet
Regendetektor Typ | - `keiner oder generisch` -> es wird ein H/L Pegel an Pin 9 erwertet<br/> - `Stall.biz` -> Auswertung der Werte lt. folgender Liste:
Stall.biz Regendetektor Regenerkennung Einschaltschwelle | Analogwert bei dessen Überschreitung "Regen erkannt" wird
Stall.biz Regendetektor Regenerkennung Ausschaltschwelle | Analogwert bei dessen Unterschreitung "Regen nicht erkannt" wird
Stall.biz Regendetektor Heizung Einschaltschwelle | Analogwert bei dessen Überschreitung die Heizung eingeschaltet wird
Stall.biz Regendetektor Heizung Ausschaltschwelle | Analogwert bei dessen Überschreitung die Heizung wieder ausgeschaltet wird


**Hinweis:**<br>
Bei Regenerkennung wird generell sofort ein Telegramm gesendet!