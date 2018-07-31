Direktverknüpfungen erfolgen 
 - bei Sturm über den kurzen Tastendruck (SHORT_...)
 - bei Regen über den langen Tastendruck (LONG_...)

Soll ein Aktor mit der Wetterstation direktverknüpft werden und bei **Sturm** schalten, sind nach dem Anlegen der Direktverknüpfung folgende Einstellungen anzupassen:
 - SHORT_ACTION_TYPE: **JUMP_TO_TARGET**
 - LONG_ACTION_TYPE: **INACTIVE**

Auf der Seite des Senders (im Bild links) sind die gewünschten Schwellwerte einzustellen.

Als Hilfe kann man sich an diesem Screenshot orientieren:
![DV_Regen](https://raw.githubusercontent.com/jp112sdl/HB-UNI-Sen-WEA/master/Images/CCU_DV_Sturm.png)