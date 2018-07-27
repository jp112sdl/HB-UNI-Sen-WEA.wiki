# Ermitteln der besten Kapazität für das Feintuning der Antenne

Der Blitzdetekor-Baustein AS3935 besitzt intern eine Reihe von 16 verschiedenen Kondensatorwerten (0 - 120pF in 8pF-Schritten), um die Empfangsfrequenz von 500kHz genau auf die Antenne abstimmen zu können, weil nur dann die Blitzerkennung am emfindlichsten reagiert.

Nachdem die Schaltung bereits aufgebaut ist, wird der Sketch [AS3935_Calibration.ino](https://github.com/jp112sdl/HB-UNI-Sen-WEA/blob/master/AS3935_Calibration/AS3935_Calibration.ino) auf den Arduino Pro Mini geflasht.

Anschließend ist in der seriellen Konsole etwa sowas zu sehen:
```
tune antenna to capacitor 0 gives frequency: 3002 = 474560 Hz
tune antenna to capacitor 1 gives frequency: 2966 = 474560 Hz
tune antenna to capacitor 2 gives frequency: 2961 = 473760 Hz
tune antenna to capacitor 3 gives frequency: 2952 = 472320 Hz
tune antenna to capacitor 4 gives frequency: 2942 = 470720 Hz
tune antenna to capacitor 5 gives frequency: 2936 = 469760 Hz
tune antenna to capacitor 6 gives frequency: 2923 = 467680 Hz
tune antenna to capacitor 7 gives frequency: 2909 = 480320 Hz
tune antenna to capacitor 8 gives frequency: 2909 = 465440 Hz
tune antenna to capacitor 9 gives frequency: 2903 = 464480 Hz
tune antenna to capacitor 10 gives frequency: 2894 = 463040 Hz
tune antenna to capacitor 11 gives frequency: 2885 = 461600 Hz
tune antenna to capacitor 12 gives frequency: 2871 = 459360 Hz
tune antenna to capacitor 13 gives frequency: 2868 = 458880 Hz
tune antenna to capacitor 14 gives frequency: 2859 = 457440 Hz
tune antenna to capacitor 15 gives frequency: 2850 = 456000 Hz 
```

Hier liegt die am besten passende Kapazität (am dichtesten an 500kHz liegend) bei Kondensator **7**.

Dieser Wert ist **mit 8 zu multiplizieren** (bei dem Beispiel hier also **56**) und in den [Geräteeinstellungen](CCU_Geräteeinstellungen) in das Feld "**Blitzdetektor Kapazität**" einzutragen.

