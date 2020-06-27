![wiring](https://github.com/jp112sdl/HB-UNI-Sen-WEA/blob/master/Images/wiring.png)

Der Schaltplan kann auch als [Fritzing-Datei heruntergeladen](https://github.com/jp112sdl/HB-UNI-Sen-WEA/raw/master/Images/wiring.fzz) werden.

**Anschlüsse der HB-UNI-Sen-WEA Platine:**

![pcb](https://github.com/jp112sdl/HB-UNI-Sen-WEA/blob/master/Images/PCB_Connectors.jpeg)

**Belegung des Blitzsensors:**

![as3935](https://github.com/jp112sdl/HB-UNI-Sen-WEA/blob/master/Images/Connect_AS3935.jpeg)

### **EDIT 28.06.2020:**<br/>
Der AS3935 kann auch an den I2C Bus angeschlossen werden.
Falls I2C verwendet wird, müssen die Kommentarzeichen in der [Sensors/Sens_As3935.h:9](https://github.com/jp112sdl/HB-UNI-Sen-WEA/blob/ee1fdf192a4c507b76f22ade8f0c6d31401411f6/Sensors/Sens_As3935.h#L9) entfernt werden.

### **Verwendung des Ventus W132 Windmessers**
=> https://homematic-forum.de/forum/viewtopic.php?f=76&t=44245&p=587088#p587018