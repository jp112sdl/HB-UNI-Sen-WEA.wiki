Direktverknüpfungen erfolgen 
 - bei Sturm über den kurzen Tastendruck (SHORT_...)
 - bei Regen über den langen Tastendruck (LONG_...)

Soll ein Aktor mit der Wetterstation direktverknüpft werden und bei **Regen** schalten, sind nach dem Anlegen der Direktverknüpfung folgende Einstellungen anzupassen:
 - SHORT_ACTION_TYPE: **INACTIVE**
 - LONG_MULTIEXECUTE: **OFF**
 - LONG_ACTION_TYPE: **JUMP_TO_TARGET** _(sollte bereits eingestellt sein, aber noch mal kontrollieren)_

Die Einstellungen des Senders (linke Seite) für die Windgeschwindigkeiten sind hier irrelevant.

Als Hilfe kann man sich an diesem Screenshot orientieren:
![DV_Regen](https://raw.githubusercontent.com/jp112sdl/HB-UNI-Sen-WEA/master/Images/CCU_DV_Regen.png)