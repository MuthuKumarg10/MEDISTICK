# Hardware
[Components list](components-list.md) · [Back to README](../README.md)

## Circuit
![Circuit diagram](circuit-diagrams/circuit-diagram.png)

The diagram shows the Arduino UNO with the sound sensor, pulse sensor, HC-SR04, temperature module, relay module, LED strip marked DC 12 V, a blue LED with series resistor and a power module.

## Connections and pins
Exact Arduino pin numbers are not legible in the source diagram and are not listed in the report. Confirm them against the firmware or the physical prototype before wiring.

The diagram does not show the ESP-01 or a UV lamp. The ESP-01 is a 3.3 V device, so check its supply and logic levels before connecting it to a 5 V UNO. The 12 V load also needs its own suitable supply, although the sources document only 5 V DC.

## ESP32-CAM
![ESP32-CAM setup](circuit-diagrams/esp32-cam-setup.png)

The ESP32-CAM connects by USB to a laptop, which displays its output.

## Assembly
![Layout](../media/hardware-images/prototype-layout.jpg)

The modules are mounted on a clear plastic enclosure and joined with jumper wires. A step-by-step assembly record and PCB design are not available.

## Suggested test procedure
This is a checklist for future testing, not a record of completed tests.
1. With loads disconnected, check supply voltages and polarity.
2. Test each sensor alone through the Serial Monitor.
3. Compare temperature readings with a reference thermometer.
4. Test presence detection with a doll or object, never an infant.
5. Test relay switching with a low-voltage indicator in place of UV.
6. Check Blynk updates, notifications and behaviour after Wi-Fi loss.
