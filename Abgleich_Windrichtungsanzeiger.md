### Ermitteln der analogen Messwerte der verschiedene Positionen des Windrichtungsanzeigers

Damit der Windrichtungsanzeiger ordnungsgemäß arbeitet, muss er abgeglichen werden.<br>
Dabei müssen für alle 16 Positionen _(8 Reedkontakte, die je nach Position des Magneten einzeln oder auch nebeneinanderliegend geschaltet werden)_ die Messwerte am analogen Eingang A2 ermittelt werden.<br>

Es empfiehlt sich, die Analog-Werte des Widerstandzirkels **vor** dem Flashen der `HB-UNI-Sen-WEA.ino` zu ermitteln.<br>

Zu diesem Zweck flasht man den Sketch `WinddirResistorTest/WinddirResistorTest.ino` auf den Arduino Pro Mini.<br>

Unmittelbar danach ist im seriellen Monitor (57600 Baud) der gemessene Analogwert zu sehen (`A2 = ...`). _Die Ausgabe von `idx = ` ist hier noch irrelevant._ <br>
Diesen Wert notieren und den Windrichtungsmesser langsam im Uhrzeigersinn weiterbewegen, bis der nächste Wert zu erscheint.<br>
Das ganze Prozedere sollte 1x ringsum 16 verschiedene Analogwerte ergeben.<br>
Man kann diese nun ins Array [(Zeile 13)](https://github.com/jp112sdl/HB-UNI-Sen-WEA/blob/724c120519640d56590500ac2d985ecd0458dfc7/WinddirResistorTest/WinddirResistorTest.ino#L13) eintragen und den Sketch erneut flashen.<br>
Zur Kontrolle sollte nun der Index des Arrays der Windrichtung angezeigt werden (`idx = `).<br><br>

Die ermittelten 16 Werte müssen anschließend in das Array<br>
`const uint16_t WINDDIRS[] = { 33 , 71, 51 ..., 41 };`<br>
der `HB-UNI-Sen-WEA.ino` eingetragen werden.<br>
Der 1. Wert entspricht Norden, dann geht es in 22,5° Schritten im Uhrzeigersinn weiter.<br><br>
