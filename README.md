# Smart Relay for Apple Home

Firmware and schematic for a smart relay that sits in the 220 V line and appears in Apple Home as a lamp. The relay is
switched from the Home app only — there is no local on/off control by design. The button on the case is a service
button used for setup, and the LED inside it shows the HomeSpan status.

If you have any questions, feel free to ask them in my [Telegram channel](https://t.me/drone_tales).

**What it does**

- Installs in the 220 V line between the supply and the load: a lamp, a fan, a pump, anything with a switch.
- In Apple Home it is a light — on/off, scenes, automations, Siri.
- Control is software only. The relay has no handle and no physical switch.
- Nothing leaves the house: no account, no cloud, no app of ours.

> **Safety first.** This device switches mains voltage. Work with the breaker off, never touch the board while it is
> connected to 220 V, and put the finished device in a proper enclosure. If you are not confident working with mains
> wiring, ask an electrician.

**Components used**

- 1-channel 5 V relay module - 1 pc.
- ESP32C3FN4 Super Mini - 1 pc.
- 5 V 1 A power supply - 1 pc.
- 3000 µF (3 mF) electrolytic capacitor, 6.3 V - 1 pc.
- 2N2904 transistor - 1 pc.
- 1 kΩ resistor - 1 pc.
- 220 Ω resistor - 1 pc.

**Arduino libraries used**

- esp32 by Espressif Systems - 3.3.7
- HomeSpan - 2.1.7

**Arduino IDE settings**

- Board: ESP32C3 Dev Module
- ESP CDC On Boot: Enabled
- CPU Frequency: 80MHz (WiFi)
- Core Debug Level: None
- Erase All Flash Before Sketch Upload: Disabled
- Flash frequency: 80Mhz
- Flash Mode: QIO
- Flash Size: 4MB (32Mb)
- JTAG Adapter: Disabled
- Partition Scheme: Huge APP (3MB No OTA/1MB SPIFFS)
- Upload Speed: 921600
- Zigbee Mode: Disabled
- Programmer: Esptool

## Wiring

![Wiring diagram](wiring/RelayWiring.png)

The full schematic, editable in [Fritzing](https://fritzing.org/), is in `wiring/Relay Wiring.fzz`.

| Connector | Signal | Goes to |
|-----------|--------|---------|
| J1 | Relay 5V / Relay Signal / Relay GND | 5 V, GPIO10, GND |
| J5 | Relay 220 IN / Relay 220 OUT | relay contacts, in the 220 V line |
| J2 | 5V PWR / GND PWR | 5 V power supply |
| J3 | BTN LED+ / BTN LED− | status LED in the service button, through Q1 |
| J4 | BTN 1 / BTN 2 | GPIO9 / GND — the service button |
| J6 | 220 LINE IN / 220 NE IN | mains input |
| J7 | OUT 220 NE / OUT 220 LINE | output to the load |

**What the extra parts do**

- **Q1 (2N2904) + R1 (1 kΩ) + R2 (220 Ω)** — the status LED in the service button runs from 5 V, while the ESP32 pin
  gives 3.3 V, so the transistor drives it. The base is fed from GPIO8 through R1, and the LED with R2 sits in the
  collector circuit.
- **C1 (3000 µF)** — buffers the 5 V rail next to the relay, so the coil current does not sag the supply.

## First start and pairing

1. Flash the sketch and open the Serial Monitor at **115200**.
2. On the first boot, HomeSpan opens its own Wi-Fi access point for setup. The network name and password are printed
   on the serial console.
3. Join that network from your phone and add the accessory in the Home app with the setup code **630-05-322**
   (eight digits `63005322`, as set in the firmware).
4. After pairing, the device joins your home Wi-Fi and appears in the Home app as a lamp.

The device needs a **2.4 GHz** network — the ESP32-C3 has no 5 GHz radio.

The button on GPIO9 is the HomeSpan service button, mounted on the case next to the status LED. It is used only for
setup: it puts the device back into pairing mode and resets the HomeKit pairing. It does not switch the load — that is
what the Home app is for. See the [HomeSpan documentation](https://github.com/HomeSpan/HomeSpan) for the exact button
gestures.

## Behaviour notes

- The relay is driven from **GPIO10**: the pin goes HIGH when the light is on.
- The relay state is **not** stored in NVS. After a power cut the device comes back with the load **off** — a
  deliberate fail-safe default.
- There is **no OTA**: the partition scheme is `Huge APP`, so updates are done over USB. Plan for physical access to
  the device after installation.
- The pairing code is fixed in the sketch (`homeSpan.setPairingCode("63005322")`). Change it there if you want a
  different one for your build.

## Troubleshooting

- **The device does not appear in the Home app** — check the setup code, and make sure the phone is on a 2.4 GHz
  network. If pairing went wrong, press the service button to reset the HomeKit pairing and start again.
- **Serial output is empty** — `ESP CDC On Boot` must be enabled, and the monitor speed must be 115200.
- **The relay clicks but the lamp does not light** — check the mains wiring: the relay contacts must be in the
  **line**, and J6/J7 must be connected the right way round.
- **Nothing clicks at all** — check that the relay module is powered from 5 V and that its signal input is on
  GPIO10.
- **The status LED does not light** — check Q1, R1 and R2, and that the LED is connected with the correct polarity.

## License

GPL-3.0 — see [LICENSE](LICENSE).
