# Shelly 1 Mini Gen4

![](https://github.com/DrFelixWeird/Shelly-Mini-Gen4-ESPHome/blob/main/Pictures/Shelly-1Mini-Gen4/case.jpg)

## Table of Contents
1. Technical Specifications
2. External Pin Assignment
3. Internal Pin Assignment
4. Required Tools
5. Preparation
6. Flashing ESPHome

---

### 1. Technical Specifications

Supply Voltage:
- 110-240 V~ 50/60 Hz

Switching limits:
- max. 8 A/2000 W @ 240 V AC
- max. 5 A/150 W @ 30 V DC

Controller:
- ESP32-C6 with 8 MB of flash memory in a QFN40 package
- Single-core microprocessor
- 2.4 GHz Wi-Fi only (Wi-Fi 6) 
- Bluetooth 5 (LE)
- Zigbee 3.0
- Thread 1.3
- No current or voltage measurement

Datasheet ESP32-C6: https://documentation.espressif.com/esp32-c6_datasheet_en.pdf

---
### 2. External Pin Assignment

| Shelly Terminal |  External connection   |                                                 Note                                                 |
| :-------------: | :--------------------: | :--------------------------------------------------------------------------------------------------: |
|       SW        | external Button/Switch | Optional; enables control via hardware buttons/switches depending on configuration (110-240 V AC IN) |
|        O        |      Output Relay      |                      Output voltage from Terminal I when the relay is energized                      |
|        I        |      Input Relay       |             Input voltage to be switched for Terminal O (AC or DC; see switching limits)             |
|        L        |      Input Phase       |                                     Connect to Phase 110-240V AC                                     |
|        N        |     Input Neutral      |                                          Connect to Neutral                                          |

---

### 3. Internal Pin Assignment

![](https://github.com/DrFelixWeird/Shelly-Mini-Gen4-ESPHome/blob/main/Pictures/Shelly-1Mini-Gen4/pcb_bottom.png)

#### Testpoints:

| Color in image | Purpose    | Note                              |
| -------------- | ---------- | --------------------------------- |
| red            | EN/CHIP_PU | Reset-pin; activ-low              |
| purple         | 3,3V/VDD   | 3,3V supply voltage               |
| turquoise      | BOOT       | Boot-mode-pin                     |
| green          | RX         | UART Recive (ESP's perspective)   |
| yellow         | TX         | UART Transmit (ESP's perspective) |
| dark red       | GND        | Ground                            |
#### Components:

| Marking | Components          | ESP-Pin |
| ------- | ------------------- | ------- |
| D1      | LED                 | GPIO 5  |
|         | Relay               | GPIO 10 |
|         | Input (SW-terminal) | GPIO 12 |
| SW1     | Button              | GPIO 22 |

---

### 4. Required Tools

- Spudger or similar plastic tool
- USB-UART adapter with 3.3V logic level
- Computer & web browser (to upload the program to the ESP)
- ESPHome Device Builder (locally on the computer or remotely, e.g., on Home Assistant)
- Two test leads with hooks or alligator clips (to supply voltage to the board later)
- Lab bench power supply (preferably with a current display)
- Dupont wires
- Three test probes (to make contact with the test points - Dupont wires will also work)


---

### 5. Preparation

#### 5.1 Safety

##### Caution:
> Never open the Shelly while it is still connected to the line. Note that the capacitors in the Shelly can retain a dangerous voltage for an extended period of time even after the line has been disconnected.

##### Note
> It is recommended that you wear protective gloves when opening the Shelly to reduce the risk of injury in case the opening tool slips.

#### 5.2 Open the Shelly

![](https://github.com/DrFelixWeird/Shelly-Mini-Gen4-ESPHome/blob/main/Pictures/Shelly-1Mini-Gen4/open_case.png)

To open the Shelly, it’s best to hold it so that the openings of the gray terminal block are facing you. Then slide the spudger under the terminal block and carefully pry open the lower half of the case. Note that the sticker on the back may still be holding the case halves together.

Be careful not to lose the small plastic cap for the button. It's just loosely sitting in the lower half of the case. Once the lower half of the case is removed, you can pull the circuit board out of the upper half of the case.

![](https://github.com/DrFelixWeird/Shelly-Mini-Gen4-ESPHome/blob/main/Pictures/Shelly-1Mini-Gen4/pcb_top.png)

On the front of the circuit board, you'll see, among other things, the gray terminal block, the black relay, two yellow capacitors, and one brown capacitor. The brown capacitor buffers the voltage before it enters the voltage converter, which supplies the 3.3V for the ESP. The voltage converter is located below the relay.

![](https://github.com/DrFelixWeird/Shelly-Mini-Gen4-ESPHome/blob/main/Pictures/Shelly-1Mini-Gen4/pcb_bottom.png)

On the back, you'll find, among other things, the ESP, the test points around the ESP, an LED (D1), and a pushbutton (SW1).

#### 5.3 Connecting a power supply to the Shelly

Use the leads of the brown capacitor on the top side to supply the board with a low voltage, so that we can flash the ESP safely. To do this, set your lab bench power supply to 5V and a current limit of 300mA. But don’t turn on the power output just yet. Now connect the power supply to the leads of the brown capacitor using two test leads or alligator clips. The capacitor usually has a white mark with a “-” on the negative side. Make sure the positive and negative terminals on your connectors do not touch each other.

##### Caution!
> Be sure not to reverse the positive and negative connections here, as this could damage the ESP or cause the capacitor to explode.

At this point, you can turn on the 5-volt power supply to test it. The ESP should draw about 60 mA, and the LED D1 should flash with the original Shelly firmware. You can turn the 5-volt power supply off again for now. If the LED doesn’t flash, check your wiring again.

#### 5.4 Preparing the Firmware

In the ESPHome Device Builder, create a new device, select “Empty Configuration,” and give it a  name. Now copy the appropriate example configuration from this repository into the field, save it, and then click “Install.” For the installation type, select “Connected to this computer.” Now wait until the firmware has finished building. This may take a few minutes.

Once the firmware is ready, you'll be prompted to select your USB-UART adapter to flash the firmware onto the ESP.

#### 5.5 Connecting the USB-UART Adapter

Connect your USB-UART adapter to your computer. Make sure all the necessary drivers are installed. Connect the ground (GND) pin on your adapter to the ground on your lab bench power supply. Connect the RX and TX pins of your USB-UART adapter to a test probe or a Dupont wire, respectively. Connect the third test probe or Dupont wire to the common ground.

![](https://github.com/DrFelixWeird/Shelly-Mini-Gen4-ESPHome/blob/main/Pictures/Shelly-1Mini-Gen4/setup1.png)

##### Warning!
> The maximum voltage at the ESP's pins is 3.6 volts, so make sure the USB-UART adapter does not output a higher voltage at its TX/Transmit pin, as this could damage the ESP. If the voltage is higher, you'll need a logic level converter or a voltage divider.

![](https://github.com/DrFelixWeird/Shelly-Mini-Gen4-ESPHome/blob/main/Pictures/Shelly-1Mini-Gen4/setup3.png)

---
### 6. Flashing ESPHome

##### Note
> Before you flash the ESPHome firmware onto the Shelly, you could download the original firmware to your computer in case you ever want to reinstall it on the Shelly.   https://docs.espressif.com/projects/esptool/en/latest/esp32/esptool/basic-commands.html

First, you need to put the ESP on the Shelly into what's called "joint download boot mod". In this state, you can load new firmware onto the chip via UART. To do this, the BOOT pin (GPIO 9) must be pulled low while the ESP is booting.

Take the test probe that's connected to ground and hold it against the test point for GPIO 9. Then turn on the 5-volt power supply. After that, you can remove the test probe from the test point and set it aside.

![](https://github.com/DrFelixWeird/Shelly-Mini-Gen4-ESPHome/blob/main/Pictures/Shelly-1Mini-Gen4/boot_mode.png)

##### Note
> When the ESP is in the correct boot mode, LED D1 does not flash and the ESP draws about 15 mA.
> If LED D1 is flashing / the current consumption is back up to around 60 mA, the ESP is not in the correct boot mode and is running its original firmware. In this case, turn off the 5-volt power again, connect the test probe to the GPIO 9 test point once more, and turn the 5-volt power back on.


Now take the two test probes connected to the RX and TX pins on your USB-UART adapter and hold them both against the test points with one hand.

![](https://github.com/DrFelixWeird/Shelly-Mini-Gen4-ESPHome/blob/main/Pictures/Shelly-1Mini-Gen4/flashing.png)

##### Important
> You must connect the RX and TX pins of the USB-UART adapter “crosswise” to the RX and TX test points. For example, the TX (transmit) pin of the USB-UART adapter must be connected to the RX (receive) test point on the ESP.

![](https://github.com/DrFelixWeird/Shelly-Mini-Gen4-ESPHome/blob/main/Pictures/Shelly-1Mini-Gen4/setup2.png)

With your other hand, select the USB-UART adapter on the computer and start the flashing process. Keep the RX and TX test probes on the test points throughout the entire flashing process until you receive a signal indicating that the flashing process has been successfully completed.

Now you need to restart the Shelly so it can run the ESPHome firmware. To do this, briefly turn the 5-volt power supply off and then back on. The ESP should now appear as “online” in the ESPHome Device Builder.
