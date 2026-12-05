# Ally_04 Raspberry Pi installation

This guide sets up the current Ally_04 browser interface on a Raspberry Pi 5 and explains how the Pi sends commands to the Arduino UNO R4 Minima, which moves the fan's pull chain with a servo.

## What this installation does

- The browser interface is a local project website served from the Raspberry Pi.
- The Pi communicates with the Arduino over USB serial.
- The Arduino sketch moves the servo; the Pi does not drive the servo directly.
- The fan is powered separately from the Pi and Arduino.

**Prototype limitation:** this repository contains the browser interface and Arduino sketch, but not a finished Raspberry Pi speech-recognition/controller application. The website does not currently control the fan. The serial test below verifies Pi-to-Arduino communication; connecting speech recognition and heat-word detection to those serial commands remains a software integration task.

## Hardware

- Raspberry Pi 5 (4 GB), Raspberry Pi power supply, 64 GB microSD card and touch display
- USB microphone
- Arduino UNO R4 Minima and USB-A-to-USB-C data cable
- DS3240 servo
- Hobbywing UBEC set to 6.0 V and Zeee 2S LiPo battery
- Fan with pull-chain switch

Use the UBEC and battery only for the servo. Do not power the servo from a Raspberry Pi or Arduino 5 V pin. The fan's 120 V mains supply is separate and can cause serious injury; keep it disconnected during setup and have a qualified person check the final fan and mains installation.

## 1. Set up Raspberry Pi OS

1. On another computer, use Raspberry Pi Imager to write **Raspberry Pi OS (64-bit)** to the microSD card. Configure a user, network and password in Imager.
2. Insert the card, connect the touch display, USB microphone and Pi power supply, then boot the Pi.
3. Open a terminal and update the system:

   ```sh
   sudo apt update
   sudo apt full-upgrade -y
   sudo reboot
   ```

4. After reboot, connect the Pi to the network.

## 2. Copy and open the Ally interface

In a terminal on the Pi, clone the project and start its local web server:

```sh
cd ~
git clone https://github.com/ystyze-dev/Ally_04.git
cd ~/Ally_04
python3 -m http.server --bind 127.0.0.1 8000
```

Leave that terminal running. Open the Pi's browser and visit `http://127.0.0.1:8000/`. The project entry page redirects to the Ally website.

To stop the server, focus its terminal and press `Ctrl+C`. The server is for local use; keep the `127.0.0.1` binding unless you intentionally need access from another trusted device.

## 3. Upload the servo sketch

1. Keep the fan unplugged from mains. Disconnect the servo from the pull chain for the first upload and motion test.
2. Connect the Arduino to the Pi using the USB data cable.
3. Open Arduino IDE on the Pi if a compatible Linux ARM64 build is available for your Raspberry Pi OS. Otherwise, install Arduino IDE on another computer and use it to upload the sketch; the Pi can still control the Arduino over USB afterward.
4. In Arduino IDE, install the **Arduino UNO R4 Boards** platform through Boards Manager, open [`Arduino Code_ServoControl.ino`](../06.%20Code/Arduino%20Code_ServoControl.ino), select **Arduino UNO R4 Minima** and its connected port, then upload.
5. The sketch uses the Servo library and expects the servo signal on Arduino pin **D9**. Its initial rest and pull angles are `20` and `80` degrees. Calibrate these angles with the chain disconnected before attaching the mechanism.

## 4. Wire the servo and its separate power supply

With the battery disconnected and the Pi powered down, wire the servo and UBEC:

| Connection | Goes to |
|---|---|
| Servo signal (usually yellow, orange or white) | Arduino D9 |
| Servo positive (usually red) | UBEC 6.0 V output positive |
| Servo ground (usually brown or black) | UBEC output ground |
| UBEC output ground | Arduino GND |
| Arduino USB port | Raspberry Pi USB-A port |
| UBEC input | 2S LiPo battery, using the UBEC's specified input connection |

Wire colors can vary; confirm the servo and UBEC pin labels/manufacturer documentation before connecting power. **Do not connect UBEC 6.0 V output positive to the Arduino 5 V pin or Raspberry Pi.** The Arduino receives logic power and serial communication over USB; the UBEC supplies servo power. The shared ground between UBEC output, servo and Arduino is required for the servo signal.

Before connecting the servo, verify the UBEC output is 6.0 V with a meter and confirm polarity. Secure the battery and wiring so they cannot move into the fan or chain. Follow the LiPo manufacturer's charging, storage and handling instructions.

## 5. Confirm Pi-to-Arduino serial communication

1. On the Pi, identify the Arduino port:

   ```sh
   python3 -m venv ~/ally-serial-venv
   ~/ally-serial-venv/bin/python -m pip install pyserial
   ~/ally-serial-venv/bin/python -m serial.tools.list_ports -v
   ```

   Note the port shown for the UNO R4, commonly `/dev/ttyACM0`. If no port appears, check the USB data cable and reconnect the Arduino. Close Arduino IDE's Serial Monitor before running the test.

2. With the servo still disconnected from the chain, run the following. Replace `/dev/ttyACM0` if your port differs:

   ```sh
   ~/ally-serial-venv/bin/python - <<'PY'
   import time
   import serial

   port = "/dev/ttyACM0"
   with serial.Serial(port, 9600, timeout=2) as arduino:
       time.sleep(2)  # The board resets when its serial port opens.
       print(arduino.read_all().decode(errors="replace"))
       for command in ("STATUS", "SYNC OFF", "STATUS"):
           arduino.write((command + "\n").encode())
           time.sleep(0.3)
           print(arduino.read_all().decode(errors="replace"))
   PY
   ```

   The Arduino should report its status and confirm synchronization. The sketch uses **9600 baud** and expects each command to end in a newline.

3. To verify motion, first keep the fan unplugged from mains, secure the servo, and keep hands clear of its arm. Connect servo power only after checking polarity and UBEC voltage. With the servo still disconnected from the chain, run:

   ```sh
   ~/ally-serial-venv/bin/python - <<'PY'
   import time
   import serial

   with serial.Serial("/dev/ttyACM0", 9600, timeout=2) as arduino:
       time.sleep(2)
       arduino.write(b"SYNC OFF\n")
       time.sleep(0.3)
       arduino.read_all()
       arduino.write(b"PULL\n")
       time.sleep(5)
       print(arduino.read_all().decode(errors="replace"))
   PY
   ```

   Replace the port if needed. The servo should move to the pull angle and return to rest. Disconnect power immediately if the servo binds, strains, overheats or moves unexpectedly.
4. Reconnect the chain only after the servo moves freely and its angles and attachment are calibrated. Keep the fan unplugged from mains while checking chain travel. Never place hands near the mechanism while it is powered.

## 6. Synchronize and test the fan states

The Arduino tracks the fan's four switch positions in this cycle: **OFF → LOW → MEDIUM → HIGH → OFF**. `SYNC` commands only tell the Arduino the fan's current physical position; they do not move the chain.

1. With the fan's mains power disconnected, put its mechanical switch in a known position.
2. Send the matching synchronization command, for example `SYNC OFF`, before sending a word count.
3. Send `STATUS` and confirm that the reported state matches the physical switch position.
4. Only after the chain mechanism has been safely tested, send a low-risk word count and check each chain movement. The sketch accepts a number followed by a newline:
   - `0`–`2`: OFF
   - `3`–`4`: LOW
   - `5`–`9`: MEDIUM
   - `10` or greater: HIGH
5. `STOP` requests OFF, but it may need to pull the chain through intermediate positions. It is not an emergency electrical disconnect. For an emergency, disconnect the fan's mains power using its approved switch or breaker.

**Thresholds need reconciliation before integration:** the current Arduino sketch uses the thresholds above, while the project system instructions specify 0 references = stillness, 1–3 = low, 4–7 = medium and 8+ = high. Update and test the Arduino thresholds and the future Pi controller together before using speech counts to operate the fan.

## 7. Final commissioning

Before operating the fan:

- Confirm the chain pull and release reliably select exactly one switch position per pull.
- Ensure the servo cannot snag the chain, fan structure, wiring or enclosure.
- Re-synchronize after any manual change to the fan switch.
- Keep people clear of the fan and moving chain during initial tests.
- Have a qualified person verify the fan's mains wiring, mounting, protective grille and electrical enclosure.
- Confirm that fan or speaker sound does not trigger the microphone logic when that software is added.
- Provide a safe way to remove power from the fan and servo.

The fan is a 120 V, 0.55 A appliance. Do not connect its mains wiring to the Raspberry Pi, Arduino or servo battery. The Pi/Arduino setup must not be treated as a substitute for a properly rated and enclosed mains switching system.

## Current software status

The website can be displayed locally using the steps above. The Arduino sketch accepts serial commands and operates the servo. A Raspberry Pi application that listens to the USB microphone, recognizes English and Spanish heat vocabulary, applies the final thresholds, and sends serial commands is not present in this repository yet; the serial verification is a hardware bring-up test, not the completed interactive installation.
