# Smart Relay for Apple Home

![License: GPL v3](https://img.shields.io/badge/license-GPL--3.0-blue)
![Platform: ESP32-C3](https://img.shields.io/badge/platform-ESP32--C3-informational)
![Connectivity: Mains 220 V + Wi-Fi](https://img.shields.io/badge/connectivity-Mains%20220%20V%20%2B%20Wi--Fi-informational)
![Firmware: HomeSpan](https://img.shields.io/badge/firmware-HomeSpan-success)
![OTA: enabled](https://img.shields.io/badge/OTA-enabled-success)
![Apple Home: HomeKit](https://img.shields.io/badge/Apple%20Home-HomeKit-success)

A relay that sits in the 220 V line and appears in Apple Home as a lamp. The ESP32-C3 with HomeSpan goes between the
supply and the load, and the only way to switch it is the Home app — there is no handle and no switch on the case.
Firmware, schematic and board layout are in this repository. Questions are welcome in my
[Telegram channel](https://t.me/drone_tales).

<img width="1280" height="640" alt="Smart Relay for Apple Home" src=".github/social-preview.png" />

> **Safety first.** This device switches mains voltage. Work with the breaker off, never touch the board while it is
> connected to 220 V, and put the finished device in a proper enclosure. The 220 V terminals and the low-voltage side
> share one PCB, so keep the mains wiring away from the ESP32, the service button and the LED wiring. If you are not
> confident working with mains wiring, ask an electrician.

**Components used**

- 1-channel 5 V relay module with an **active-high** input - 1 pc. — its contacts switch the 220 V line
- ESP32C3FN4 Super Mini - 1 pc.
- 2N3904 NPN transistor, TO-92 - 1 pc. — Q1, drives the service-button LED from 5 V
- 1 kΩ resistor - 1 pc. — R1, base resistor for Q1
- 220 Ω resistor - 1 pc. — R2, series resistor for the button LED
- 3000 µF (3 mF) electrolytic capacitor, 6.3 V - 1 pc. — C1, buffers the 5 V rail next to the relay
- 5 V 1 A power supply - 1 pc.
- Adapter board - 1 pc. — the layout is in `wiring/`; perfboard works as well
- 3-pin header (J1), four 2-pin headers (J2–J5), two 2-pin 3.5 mm screw terminals (J6, J7) - as needed
- Hookup wire, enclosure - as needed

**Tools**

- Soldering iron, multimeter, screwdriver, wire cutters, and a breaker you can switch off.

**Arduino libraries used**

- esp32 by Espressif Systems (board) 3.3.12
- HomeSpan 2.1.8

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
- Partition Scheme: No FS 4MB (2MB APP x2)
- Upload Speed: 921600
- Zigbee Mode: Disabled
- Programmer: Esptool

### Videos

1. [Apple Home: A Smart Relay for a Smart Home — Simple and Cheap](https://youtu.be/vQ_4E_zfgw4) — the complete build: an ESP32-C3, HomeSpan and a 5 V relay module in the mains line, from the schematic and the service button to pairing in the Home app. Russian audio, no English subtitles.

## Features

- Native HomeKit light over Wi-Fi (HAP), paired directly with Apple Home: on/off, scenes, automations, Siri.
- Sits in the 220 V line between the supply and the load — a lamp, a fan, the pump at the dacha, a strip light.
- Control is software only: no handle, no physical switch, nothing to flip by accident.
- The button on the case is a HomeSpan service button; the LED in it shows the HomeSpan status.
- The relay state is not stored: after a power cut the load comes back **off** (fail-safe).
- OTA firmware updates over Wi-Fi, with rollback if a new image does not start.
- No cloud, no account, no app of ours; everything stays on the local network.
- Open source (GPL-3.0); the firmware and the editable Fritzing schematic are in the repository.

## How it works

The ESP32-C3 runs HomeSpan and exposes one accessory: a light. The HomeKit `On` characteristic is passed straight to
GPIO10 in `LampRelay::update()`: HIGH closes the relay, LOW opens it. The firmware keeps no state of its own — the
Home app is the only controller, and the relay follows it.

There is no local switch by design, and the button on the case is not one. It sits on GPIO9 and is the HomeSpan
service button: short presses and holds are consumed by HomeSpan for command mode, Wi-Fi setup, pairing reset and
factory reset. The LED inside that button is the status indicator; the board's own LED on GPIO8 is active-low and
hidden inside the case.

A 5 V 1 A supply feeds the ESP32 and the relay module through J1 and J2. C1 sits across the 5 V rail next to the
relay, so the coil current does not sag the supply. Q1 with R1 and R2 drives the service-button LED from 5 V: the
LED's minus is switched by the transistor, and the LED is wired in inversion.

```
Home app ──2.4 GHz Wi-Fi──► ESP32-C3 (HomeSpan) ──GPIO10──► relay module ──► load
                               │
                               ├──GPIO8──► Q1 ──► service-button LED
                               └──GPIO9◄── service button
```

The relay contact is in the **line**, and the neutral goes straight through from J6 to J7. The load current is
limited by the relay module's contact rating.

## Wiring

![Wiring diagram](wiring/RelayWiring.png)

The full schematic and the board layout, editable in [Fritzing](https://fritzing.org/), are in
`wiring/Relay Wiring.fzz`.

| Connector | Signal | Goes to |
|-----------|--------|---------|
| J1 (3-pin) | Relay 5V / Relay Signal / Relay GND | 5 V, GPIO10, GND |
| J2 (2-pin) | 5V PWR / GND PWR | 5 V power supply |
| J3 (2-pin) | BTN LED+ / BTN LED− | 5 V / LED in the service button, through Q1 and R2 |
| J4 (2-pin) | BTN 1 / BTN 2 | GPIO9 / GND — the service button |
| J5 (2-pin) | Relay 220 IN / Relay 220 OUT | relay contacts, in the 220 V line |
| J6 (2-pin, 3.5 mm) | 220 LINE IN / 220 NE IN | mains input |
| J7 (2-pin, 3.5 mm) | OUT 220 NE / OUT 220 LINE | output to the load |

**What the extra parts do**

- **Q1 (2N3904, NPN) + R1 (1 kΩ) + R2 (220 Ω)** — the status LED in the service button runs from 5 V, while the ESP32
  pin gives 3.3 V, so Q1 switches it. The base is fed from GPIO8 through R1, the emitter goes to GND, and the LED
  with R2 sits in the collector circuit. Q1 switches the LED's minus side; the LED is wired in inversion and shows
  the HomeSpan status.
- **R1 (1 kΩ)** — limits the base current to about 2.6 mA at 3.3 V.
- **R2 (220 Ω)** — sets the LED current to about 13 mA from 5 V.
- **C1 (3000 µF)** — buffers the 5 V rail next to the relay, so the coil current does not sag the supply.

Pin summary:

| GPIO | Function |
|---|---|
| GPIO8 | Status output: onboard LED (active low) and, through Q1, the service-button LED |
| GPIO9 | HomeSpan service button |
| GPIO10 | Relay control output: HIGH closes the relay |

Notes:

- The relay module must have an **active-high** input: the firmware drives the pin HIGH to switch the load on. With
  an active-low module the logic is inverted and the load is on after a power cut.
- The contacts are rated by the module, not by the firmware; check the rating against the load current. A pump or a
  fan can draw several times its nominal current at start-up.
- J6 and J7 are for mains only. Keep the 220 V wiring away from the low-voltage side and never work on the device
  with the breaker on.
- The relay module itself is not drawn in the schematic: it is an off-board part that connects through J1 (5 V,
  signal, GND) and J5 (its contacts).

## Firmware

The sketch is built with **HomeSpan 2.1.8** and **ESP32 core 3.3.12**. The compiled image uses about 1.5 MB (74%) of
the 2 MB OTA partition and about 51 KB of RAM.

`FIRMWARE_VERSION` (`1.0.4.0`) is defined once and used in the `FirmwareRevision` characteristic.
`homeSpan.setSketchVersion()` also publishes it in the HomeSpan mDNS record and serial log; it is not a HomeKit value.
Bump the constant whenever the firmware changes.

### Firmware structure

- `FIRMWARE_VERSION` — single source of the firmware version.
- `LampRelay` — HomeKit `Service::LightBulb` with a `Characteristic::On`; `update()` copies the new value to GPIO10.
- `MarkOtaValid()` — polling callback; marks the OTA image valid after the first poll.
- `setup()` — pins, HomeSpan configuration (control pin, status pin, pairing code, sketch version, OTA), then the
  accessory description: `AccessoryInformation` with the model and a serial number derived from the eFuse MAC, and
  the lamp service.
- `homeSpan.begin(...)` — `Category::Lighting`, the HomeKit name `DroneTales Lamp Switch`, and the host name base
  `LampSwitch`. HomeSpan appends the 12 hex digits of the accessory ID, so the device answers as
  `LampSwitch-<12 hex>.local` on the network while the Home app still shows `DroneTales Lamp Switch`.
- `loop()` — `homeSpan.poll()`.

### Flashing

1. Open `SmartRelay.ino` in the Arduino IDE.
2. Select **ESP32C3 Dev Module**, the correct port, and the settings above.
3. Upload over USB. The first installation, and any change of the partition scheme, must be done over USB because the
   partition table is written over the serial connection.
4. Open the Serial Monitor at **115200** baud to see HomeSpan logs (optional).

Optional command-line build:

```bash
arduino-cli compile --fqbn "esp32:esp32:esp32c3:CDCOnBoot=cdc,CPUFreq=80,FlashMode=qio,FlashSize=4M,PartitionScheme=no_fs,UploadSpeed=921600" .
```

### Pairing code

The default code is **630-05-322** (digits `63005322`), set with `homeSpan.setPairingCode("63005322")`.

- To change it permanently, edit that line and reflash.
- HomeSpan also allows changing the code at runtime. This sketch calls `setPairingCode()` on every boot, so the
  compiled-in code is restored after a reboot. For a permanent change, edit the sketch.
- During Wi-Fi setup, leave the pairing code field blank to keep the compiled-in code.

### OTA updates

OTA is enabled with `homeSpan.enableOTA()` in `setup()`, before `homeSpan.begin()`. The sketch uses the
**No FS 4MB (2MB APP x2)** partition scheme: two 2 MB application partitions, so OTA writes the inactive one while the
current firmware keeps running.

#### Updating over Wi-Fi

1. Power the relay and make sure it is connected to the same network as your computer.
2. In the Arduino IDE, open **Tools → Port** and select the device's **network port** — it is named
   `LampSwitch-<12 hex>`, the same name the serial log prints on the `HostName:` line. It appears after the device
   joins Wi-Fi; it is not a serial port.
3. Upload the sketch. On the first OTA upload the IDE asks for the OTA password: **`homespan-ota`**. The IDE keeps the
   password in memory for the rest of the session.
4. The device reboots into the new firmware. Wi-Fi credentials and HomeKit pairing are preserved.

The first installation — and any change of the partition scheme — must be done over USB. OTA also requires the device
to be online; if Wi-Fi is unavailable, use USB. Devices flashed with the earlier `Huge APP` build need that USB step
once: the old image has no second application slot, so it cannot receive an OTA update.

#### Changing the OTA password

The default OTA password is **`homespan-ota`**. To change it in the sketch, pass a password to `enableOTA()` before
`homeSpan.begin()`:

```cpp
homeSpan.enableOTA("my-new-password");
```

The password must be 1–32 characters. HomeSpan hashes it before use, but the plaintext is still compiled into the
firmware; for a secret password, use the HomeSpan CLI `O` command, which stores only a hash in NVS. A password set in
the sketch takes precedence over the NVS value and does not change it. The default password is public — change it if
the relay is on a shared network.

#### Safety checks

With the default `safeLoad` enabled, HomeSpan checks the uploaded image for its magic cookie and rejects anything that
is not a HomeSpan sketch. The check runs at the end of an upload, so a wrong binary sent to the OTA port is discarded
instead of replacing the firmware.

#### Rollback

The sketch includes `SpanRollback.h`, so an OTA image is not marked valid automatically. It stays `PENDING_VERIFY`
until `MarkOtaValid()` calls `homeSpan.markSketchOK()` from the polling callback, after the first `homeSpan.poll()`.

If the new firmware crashes before that point, the bootloader rolls back to the previous valid firmware on the next
reboot. USB uploads are not affected. Every firmware uploaded via OTA must include `SpanRollback.h` and call
`markSketchOK()`; otherwise the Arduino core validates the image before `setup()` and rollback is not possible. Once
the sketch is marked valid, a later crash no longer rolls back.

## First start and pairing

1. Flash the sketch and open the Serial Monitor at **115200**.
2. On the first boot there are no Wi-Fi credentials, and HomeSpan does not start the setup access point by itself: the
   serial log says `WIFI CREDENTIALS DATA NOT FOUND`. Start the access point in one of two ways:
   - type `W` in the serial console; or
   - press and hold the service button for about **3 seconds** to enter command mode, short-press twice to reach item
     3 (the LED blinks 2, then 3 times), then hold for about **3 seconds** to select it.
3. On your phone, join the **`HomeSpan-Setup`** network. Password: **`homespan`**; both are printed in the serial log
   when the access point starts.
4. The setup page should open automatically; if it does not, open [http://192.168.4.1](http://192.168.4.1).
5. Select your **2.4 GHz** home network, enter its password, and leave the pairing code field blank to keep the
   compiled-in code. Save; the device reboots and joins your home Wi-Fi.
6. In the Home app, choose **+ → Add Accessory → More Options**, select **DroneTales Lamp Switch**, and enter the setup
   code **630-05-322** (digits `63005322`). Assign a room and a name.
7. The accessory is a light: switch it on and off from the Home app, add it to scenes and automations, or ask Siri.

The device needs a **2.4 GHz** network — the ESP32-C3 has no 5 GHz radio.

The button on GPIO9 is the HomeSpan service button, mounted on the case next to the status LED. It is used for setup
only: it can start Wi-Fi setup, delete the HomeKit pairing, or reset the device. It does not switch the load — that
is what the Home app is for. See the [HomeSpan documentation](https://github.com/HomeSpan/HomeSpan) for the exact
button gestures.

## Command mode and reset

In command mode, short presses cycle through the menu; a ~3 s hold selects the item. The LED blinks the item number.

| Blinks | Action |
|---|---|
| 1 | Exit command mode |
| 2 | Reboot |
| 3 | Start Wi-Fi setup access point |
| 4 | Delete HomeKit pairing data |
| 5 | Erase Wi-Fi credentials |

To perform a **factory reset**, hold the service button for about **10 seconds**. This erases the Wi-Fi credentials
and the HomeKit pairing data; the relay comes back off.

For diagnostics, connect USB and open a serial terminal at **115200** baud. HomeSpan accepts commands such as `?`
(help), `W` (Wi-Fi setup), `F` (factory reset) and `O` (set the OTA password). The device prints its IP address and
status at boot.

## Behaviour notes

- The relay is driven from **GPIO10**: the pin goes HIGH when the light is on.
- The firmware starts with the relay **off**: `setup()` writes LOW to GPIO10 and HomeKit starts from "off".
- The relay state is **not** stored in NVS. After a power cut the device comes back with the load **off** — a
  deliberate fail-safe default.
- OTA is enabled; the partition scheme is `No FS 4MB (2MB APP x2)`. The first installation and any partition-scheme
  change are done over USB. The default OTA password is `homespan-ota`.
- The pairing code is fixed in the sketch (`homeSpan.setPairingCode("63005322")`).
- The network name is `LampSwitch-<12 hex>.local`: `LampSwitch` is the host name base passed to `homeSpan.begin()`,
  and HomeSpan appends the accessory ID, so several relays can share one network without colliding. The HomeKit name
  stays `DroneTales Lamp Switch`.
- The button on the case is a service button. It never switches the load; the Home app is the only controller.
- The onboard LED on the ESP32-C3 SuperMini is connected between GPIO8 and + through a resistor, so it is active-low
  and hidden inside the case. The service-button LED is driven through Q1 and switched on its minus side, so it is
  wired in inversion; watch the button LED for the HomeSpan status.

## Troubleshooting

| Problem | What to check |
|---|---|
| The device does not appear in the Home app | Check the setup code and that the phone is on a 2.4 GHz network. Press the service button to reset the HomeKit pairing and try again. |
| No `HomeSpan-Setup` network appears | HomeSpan does not start the access point by itself: enter command mode (~3 s hold), select item 3 (3 blinks) and hold ~3 s, or type `W` in the serial console. |
| "Unable to add accessory" | Wrong setup code, or a stale pairing: delete the pairing data (command mode item 4) and retry. |
| Serial output is empty | `ESP CDC On Boot` must be enabled, and the monitor speed must be 115200. |
| The relay clicks but the lamp does not light | Check the mains wiring: the relay contacts must be in the **line**, and J6/J7 must be connected the right way round. |
| Nothing clicks at all | Check that the relay module is powered from 5 V, that its signal input is on GPIO10, and that the module input is active-high. |
| The light is on after a power cut | The relay module has an active-low input; the firmware assumes active-high. |
| The status LED does not light | Check Q1, R1, R2 and the LED polarity (BTN LED+ to 5 V, BTN LED− to the collector). |
| The onboard status LED is inverted | Expected: the ESP32-C3 SuperMini LED on GPIO8 is active-low. Watch the service-button LED instead. |
| The board does not boot and stays in download mode | The service button (GPIO9) is held at power-up. Release it and press RESET. |
| USB upload fails | Hold **BOOT**, press and release **RESET**, release **BOOT**, then upload again. |
| No OTA network port in the Arduino IDE | The device must be connected to Wi-Fi and on the same subnet as the computer; wait a minute and check the serial log for `Starting OTA Server` and the `HostName:` line (`LampSwitch-<12 hex>.local`). |
| OTA upload fails with an authentication error | Use the OTA password (default `homespan-ota`); if it was changed, use the new password, or connect USB and set a new one with the CLI `O` command. |
| OTA upload is rejected or the device rolls back | The new sketch must be a HomeSpan sketch and must call `homeSpan.enableOTA()`; check that the partition scheme includes OTA. |
| OTA sketch does not fit | The OTA app partition is 2 MB; the current firmware uses about 74% of it. |
| After OTA the device returns to the previous firmware | The new image crashed before `markSketchOK()`, does not call `markSketchOK()`, or does not call `enableOTA()`; check the serial log and the new sketch. |

## Notes and limitations

- **This device switches mains voltage.** It is a DIY build, not a certified product; use an enclosure, work with the
  breaker off, and follow your local electrical rules.
- There is no physical switch by design. If the network or the home hub is down, the load cannot be switched from the
  case — that is the accepted trade-off.
- The relay state is not stored; after a power cut the load is off. HomeKit also starts from "off".
- The load current is limited by the relay module's contacts and by the PCB terminals, not by the firmware.
- The OTA app partition is 2 MB, and the current firmware uses about 74% of it.
- The pairing code is compiled into the firmware; edit the sketch for a permanent change.
- The ESP32-C3 supports 2.4 GHz Wi-Fi only.
- Remote access requires a home hub (HomePod or Apple TV).
- This is a DIY project, not an Apple-certified HomeKit accessory.

## Project layout

```
.
├── SmartRelay.ino   # firmware
├── README.md
├── LICENSE              # GPL-3.0
├── wiring/
│   ├── RelayWiring.png
│   └── Relay Wiring.fzz
└── .github/
    ├── FUNDING.yml
    └── ISSUE_TEMPLATE/
        ├── bug_report.md
        └── feature_request.md
```

## See also

- [HomeSpan](https://github.com/HomeSpan/HomeSpan) — HomeKit implementation for ESP32
- [dronetales.net/smartrelay.htm](https://dronetales.net/smartrelay.htm) — project page
- [Telegram channel](https://t.me/drone_tales)

## License

This project is licensed under the **GNU General Public License v3.0**. See [LICENSE](LICENSE).

Apple Home, HomeKit, HomePod, iPhone and iPad are trademarks of Apple Inc. This project is not affiliated with Apple.
