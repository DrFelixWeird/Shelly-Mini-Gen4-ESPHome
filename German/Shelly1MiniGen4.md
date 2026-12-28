# Shelly 1 Mini Gen4

![](https://github.com/DrFelixWeird/Shelly-Mini-Gen4-ESPHome/blob/main/Pictures/Shelly-1Mini-Gen4/case.jpg)

## Inhaltsverzeichnis
1. Technische Daten
2. Pinbelegung exten
3. Pinbelegung intern
4. Benötigte Werkzeuge
5. Vorbereitung
6. ESPHome flashen

---

### 1. Technische Daten

Versorgungsspannung:
- 110-240V~ 50/60 Hz

Schaltvermögen:
- max. 8A/2000W @ 240V AC
- max. 5A/150W @ 30V DC

 Controller:
- ESP32-C6 mit 8 MB Flash im QFN40-Gehäuse
- Single-Core Mikroprozessor
- Nur 2,4 GHz WLAN (WiFi 6)
- Bluetooth 5 (LE)
- Zigbee 3.0
- Thread 1.3
- keine Strom- und Spannungsmessung

Datenblatt ESP32-C6: https://documentation.espressif.com/esp32-c6_datasheet_en.pdf

---
### 2. Pinbelegung extern

| Klemme Shelly |   Anschluss extern   |                                               Hinweis                                               |
| :-----------: | :------------------: | :-------------------------------------------------------------------------------------------------: |
|      SW       | ext. Taster/Schalter | Optional; ermöglicht Steuerung über Hardware-Taster/-Schalter je nach Konfiguation (110-240V AC IN) |
|       O       |    Output Relais     |                Ausgang geschaltete Spannung von Klemme I, wenn Relais geschaltet ist                |
|       I       |     Input Relais     |            Eingang von zu schaltender Spannung/AC oder DC (siehe Grenzen Schaltvermögen)            |
|       L       |    Eingang Phase     |                                     Anschluss Phase 110-240V AC                                     |
|       N       |   Eingang Neutral    |                                       Anschluss Neutralleiter                                       |

---

### 3. Pinbelegung intern

![](https://github.com/DrFelixWeird/Shelly-Mini-Gen4-ESPHome/blob/main/Pictures/Shelly-1Mini-Gen4/pcb_bottom.png)

#### Testpunkte:

| Farbe im Bild | Bezeichnung | Hinweis                            |
| ------------- | ----------- | ---------------------------------- |
| Rot           | EN/CHIP_PU  | Reset-Pin; Aktiv-Low               |
| Lila          | 3,3V/VDD    | 3,3V Versorgungsspannung           |
| Türkis        | BOOT        | Boot-Modus-Pin                     |
| Grün          | RX          | UART Empfang (vom ESP aus gesehen) |
| Gelb          | TX          | UART Senden (vom ESP aus gesehen)  |
| Dunkelrot     | GND         | Masse/Ground                       |
#### Komponenten:

| Bezeichnung | Komponente        | ESP-Pin |
| ----------- | ----------------- | ------- |
| D1          | LED               | GPIO 5  |
|             | Relais            | GPIO 10 |
|             | Input (SW-Klemme) | GPIO 12 |
| SW1         | Taster            | GPIO 22 |

---

### 4. Benötigte Werkzeuge

- Spudger oder vergleichbares Öffnungswerkzeug aus Plastik
- USB-UART-Adapter mit 3,3V Logiklevel
- Computer & Webbrowser (um das Programm auf den ESP hochzuladen)
- ESPHome Device Builder (lokal auf dem Computer oder remote z.B. auf Homeassistant)
- Zwei Prüf- oder Krokodilklemmen (um später eine Spannung in die Platine einzuspeißen)
- Labornetzteil (am besten mit Stromanzeige)
- Dupontkabel
- drei Testspitzen (um die Testpunkte zu kontaktieren - es funktionieren auch Dupontkabel mit Stecker)


---

### 5. Vorbereitung

#### 5.1 Sicherheit

##### Achtung, Lebensgefahr!
> Öffne den Shelly niemals, wenn er noch mit dem Stromnetz verbunden ist. Beachte, dass die Kondensatoren im Shelly auch nach dem Trennen der Spannungsversorgung noch über längere Zeit eine gefährliche Spannung halten können.

##### Hinweis
> Es wird empfohlen, beim Öffnen des Shellys Schutzhandschuhe zu tragen, um die Verletzungsgefahr zu reduzieren, falls man mit dem Öffnungswerkzeug abrutscht.

#### 5.2 Shelly öffnen

![](https://github.com/DrFelixWeird/Shelly-Mini-Gen4-ESPHome/blob/main/Pictures/Shelly-1Mini-Gen4/open_case.png)

Um den Shelly zu öffnen, hältst du ihn am besten so, dass die Öffnungen der Klemmen zu dir zeigen. Dann fährst du mit dem Spudger unter den grauen Klemmenblock und hebelst die untere Gehäusehälfte vorsichtig auf. Beachte, dass der Aufkleber auf der Rückseite möglicherweise die Gehäusehälften noch zusammenhält.

Pass auf, dass du die kleine Plastikkappe für den Taster nicht verlierst. Sie liegt nur locker in der unteren Gehäusehälfte. Ist die untere Gehäusehälfte ab, kannst du die Platine aus der oberen Gehäusehälfte herausziehen.

![](https://github.com/DrFelixWeird/Shelly-Mini-Gen4-ESPHome/blob/main/Pictures/Shelly-1Mini-Gen4/pcb_top.png)

Auf der Vorderseite der Platine siehst du unter anderem den grauen Klemmenblock, das schwarze Relais, zwei gelbe und einen braunen Kondensator. Der braune Kondensator puffert die Spannung, bevor sie in den Spannungswandler geht, der die 3,3V für den ESP bereitstellt. Der Spannungswandler befindet sich unter dem Relais.

![](https://github.com/DrFelixWeird/Shelly-Mini-Gen4-ESPHome/blob/main/Pictures/Shelly-1Mini-Gen4/pcb_bottom.png)

Auf der Rückseite befindet sich unter anderem der ESP, die Testpunke um den ESP herum, eine Leuchtdiode (D1) und ein Taster (SW1).

#### 5.3 Ersatzstromversorgung an den Shelly anschließen

Benutze die Beine des braunen Kondensators auf der Oberseite, um eine für dich ungefährliche Spannung in die Platine einzuspeißen, damit wir den ESP gefahrlos flashen können. Dazu stellst du dein Labornetzteil auf 5V und 300mA Strombegrenzung. Schalte aber den Spannungsausgang noch nicht ein. Nun verbindest du das Netzteil mit zwei Prüf- oder Krokodilklemmen mit den Beinen des braunen Kondensators. Der Kondensator hat meist auf der Minusseite eine weiße Markierung mit einem "-". Pass auf, dass sich Plus- und Minuspol deiner Klemmen nicht berühren.

##### Achtung!
> Achte unbedingt darauf, dass du hier Plus und Minus nicht vertauschst, da sonst der ESP zerstört werden kann oder der Kondensator explodiert.

Du kannst an dieser Stelle die 5 Volt testweise aktivieren. Der ESP sollte etwa 60 mA benötigen und die Leuchtdiode D1 sollte mit der originalen Shelly-Firmware blinken. Du kannst die 5 Volt erstmal wieder ausschalten. Wenn die LED nicht blinkt, prüfe deine Verkabelung erneut.

#### 5.4 Firmware vorbereiten

Erstelle im ESPHome Device Builder ein neues Gerät, wähle "Leere Konfiguration" und vergebe einen aussagekräftigen Namen. Kopiere nun die passende Beispielkonfiguration aus diesem Repository rein, speichere und klicke anschließend auf "Installieren". Wähle bei der Installationsart "An diesen Computer angeschlossen". Warte nun, bis die Firmware fertig gebaut wurde. Das kann ein paar Minuten dauern.

Wenn die Firmware fertig ist, wirst du aufgefordert, deinen USB-UART-Adapter auszuwählen, um die Firmware auf den ESP zu flashen.

#### 5.5 USB-UART-Adapter anschließen

Verbinde deinen USB-UART-Adapter mit deinem Computer. Stell sicher, dass alle relevanten Treiber dafür installiert sind. Verbinde die Masse/Ground/GND deines Adapters mit der Masse deiner Ersatzspannungsversorgung. Verbinde RX und TX deines USB-UART-Adapters mit je einer Testspitze oder je einem Dupontkabel. Verbinde die dritte Testspitze oder Dupontkabel mit der gemeinsamen Masse.

![](https://github.com/DrFelixWeird/Shelly-Mini-Gen4-ESPHome/blob/main/Pictures/Shelly-1Mini-Gen4/setup1.png)

##### Achtung!
> Die maximale Spannung an den Pins des ESP beträgt 3,6 Volt, stelle daher sicher, dass der USB-UART Adapter keinen höheren Spannungen an seinem TX/Transmit-Pin ausgibt, da der ESP sonst zerstört werden kann. Ist die Spannung höher, benötigst du einen Logiklevelwandler oder einen Spannungsteiler.

![](https://github.com/DrFelixWeird/Shelly-Mini-Gen4-ESPHome/blob/main/Pictures/Shelly-1Mini-Gen4/setup3.png)

---
### 6. ESPHome flashen

##### Hinweis
> Bevor du die ESPHome-Firmware auf den Shelly flashst, sollest du die originale Firmware auf deinem Computer laden, wenn du sie irgendwann wieder auf den Shelly laden möchtest.  https://docs.espressif.com/projects/esptool/en/latest/esp32/esptool/basic-commands.html

Zuerst musst du den ESP auf dem Shelly in den sogenannten "Joint download boot mode" versetzen. In diesem Zustand kannst du eine neue Firmware per UART auf den Chip laden. Dazu muss der BOOT-Pin / GPIO 9 auf Masse liegen, während der ESP startet.

Nimm also die Testspitze, die mit Masse verbunden ist, und halte sie auf den Testpunkt für GPIO 9 (Im Bild türkis eingefärbt). Schalte danach die 5 Volt Spannungsversorgung an. Dann kannst du die Testspitze wieder vom Testpunkt entfernen und beiseite legen.

![](https://github.com/DrFelixWeird/Shelly-Mini-Gen4-ESPHome/blob/main/Pictures/Shelly-1Mini-Gen4/boot_mode.png)

##### Hinweis
> Wenn der ESP im richtigen Boot-Modus ist, blinkt die LED D1 nicht und er benötigt etwa 15mA.
> Wenn die LED D1 blinkt bzw. der Stromverbrauch wieder bei rund 60 mA ist, ist der ESP nicht im richtigen Boot-Modus und führt seine originale Firmware aus. Schalte in diesem Fall die 5 Volt nochmal aus, halte die Testspitze erneut an den Testpunkt von GPIO 9 und schalte die 5 Volt nochmal an.

Nimm dir nun die beiden Testspitzen, die mit RX und TX deines USB-UART-Adapters verbunden sind und halte sie nun beide mit einer Hand auf die Testpunkte.

![](https://github.com/DrFelixWeird/Shelly-Mini-Gen4-ESPHome/blob/main/Pictures/Shelly-1Mini-Gen4/flashing.png)

##### Wichtig
> Du musst RX und TX von dem USB-UART-Adapter "über Kreuz" mit dem RX und TX Testpunkten verbinden. Also z.B. TX (Senden) vom USB-UART-Adapter muss mit dem RX (Empfangen) Testpunkt vom ESP verbunden werden.

![](https://github.com/DrFelixWeird/Shelly-Mini-Gen4-ESPHome/blob/main/Pictures/Shelly-1Mini-Gen4/setup2.png)

Mit deiner anderen Hand wählst du am Computer den USB-UART-Adapter aus und startest den Flash-Vorgang. Halte die RX und TX Testspitzen während des gesamten Flashvorgangs auf den Testpunkten, bis dir signalisiert wird, dass der Flashvorgang erfolgreich abgeschlossen ist.

Nun musst du nochmal den Shelly neustarten, damit er die ESPHome-Firmware ausführen kann. Schalte dazu die 5 Volt Versorgung kurz aus und wieder an. Der ESP sollte nun im ESPHome Device Builder als online angezeigt werden.
