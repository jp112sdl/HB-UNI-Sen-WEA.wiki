![einstellungen](https://github.com/jp112sdl/HB-UNI-Sen-WEA/blob/master/Images/CCU_Einstellungen.png)

| Einstellung | Bedeutung |
|----------|:-------------|
Sendeintervall | Zeitabstand, in der die Werte übertragen werden sollen.<br> _Achtung: Zeiten < 30 Sekunden sind nicht dauerhaft einzusetzen und dienen nur der Inbetriebnahme/Debug. Aufgrund der Telegrammlänge kommt es sonst zu Kommunikationsstörungen mit anderen HomeMatic-Geräten_
Höhe über NN | Höhe über dem Meeresspiegel - dient zur genauen Berechnung des Luftdrucks
Max. Sendeversuche | Anzahl der Sendeversuch bei bidirektionalen Meldungen (Böen, Regenerkennung).<br>_Die Werteübertragung erfolgt sonst standardmäßig "quittungslos" per Broadcast_
Anemometer Radius | Abstand zwischen Mitte Achse und Mitte Becher _(bereits ermittelte Kalibrierungsdaten sind [hier](https://github.com/jp112sdl/HB-UNI-Sen-WEA/wiki/Kalibrierungsdaten_Sensoren) zu finden.)_
Anemometer Kalibrierungsfaktor | Multiplikator, um den eigenen Windwiderstand auszugleichen _(bereits ermittelte Kalibrierungsdaten sind [hier](https://github.com/jp112sdl/HB-UNI-Sen-WEA/wiki/Kalibrierungsdaten_Sensoren) zu finden.)_
Blitzdetektor Kapazität | Kapazitätsangabe der besten Abstimmung auf 500kHz
Blitzdetektor Störererkennung | nützlich zum Debuggen: DISTURBER werden seriell ausgegeben; hat keine Auswirkung auf die Blitzerkennung
zusätzliche Benachrichtigung bei Böen über | wird die eingestelle Böengeschwindigkeit überschritten, werden unmittelbar die Daten gesendet

**Hinweis:**<br>
Bei Regenerkennung wird generell sofort ein Telegramm gesendet!