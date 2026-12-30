# BMW Sport Core xDrive for CIC

![BMW Sport Core xDrive](screenshots/showcase.png)

English · [Русский](README.ru.md)

**Sport 0.5.12.0 · xDrive 0.8.5**

**Users are responsible for all actions involving their vehicle.**

[Download the USB package](https://github.com/trayracord1-dotcom/BMW-Sport-Core-xDrive/releases/download/v0.5.12.0/BMW-Smart-Core-Stage-14-EF-USB.zip) · [SHA-256 checksum](https://github.com/trayracord1-dotcom/BMW-Sport-Core-xDrive/releases/download/v0.5.12.0/SHA256SUMS.txt)

Sport Displays shows engine speed, estimated power, engine torque, coolant temperature and boost pressure. xDrive Monitor shows the requested and reported transfer case clutch locking torque in Nm. Both apps share a diagnostic service.

## Compatibility

The controller's identification response determines which profile the apps use. Cars with the same chassis code can have different engines, transmissions and transfer cases. Windows tests covered 21 DDE profiles and 59 combinations of controller variant and diagnostic index using simulated replies. An unrecognized index disables polling for that profile.

| Engines | DDE profiles | Available engine data |
|---|---|---|
| M47, M57 | D50M47B1, D50M57B1, D50M57E0, D50M57E1 | RPM, torque, coolant temperature, absolute intake pressure and atmospheric pressure |
| M47, M57, M67 | D60M47A0, D60M57A0, D60M57D0, D62M57A0, D62M57B0, D63MM670 | All of the above plus oil temperature. UBATT is available only on D62M57A0 |
| N47 | D70N47A0, D70N47B0, D71N47A0, D71N47B0, D71N47C0, D71N47D0, D72N47B0, D73N47A0 | RPM, torque, coolant temperature, absolute intake pressure and atmospheric pressure |
| N57 | D73N57B0, D73N57C0, D73N57D0 | RPM, torque, coolant temperature, absolute intake pressure and atmospheric pressure |

Windows tests covered 69 petrol DME identities across the E and F series. Depending on the controller, the direct 22 40 00 read supplies RPM, coolant temperature and engine torque. MSD80 and MEVD172 provide all three. Compatibility depends on the controller and firmware. Installation requires CIC with CFW.

VGSG90, VGSG70 and LMV_01 provide requested and reported clutch locking torque. For LMV_01, both values must pass their respective quality checks. Transmission fluid temperature and the torque converter indicator require GS19D 0204/534C. A dash indicates missing data. Engine oil temperature is available only on the DDE6 profiles listed above. Oil level is excluded.

## Reading the gauges

Power is calculated from engine speed and torque. Boost is the difference between absolute intake pressure and atmospheric pressure. UBATT shows the supply voltage at the DDE.

When the transfer case input torque cannot be estimated reliably, the display defaults to **FRONT 50% / 50% REAR**. Clutch readings alone cannot establish the torque delivered to each driveshaft.

## Screenshots

These Windows screenshots use simulated values. Each theme is available in both display sizes.

![M Blue](screenshots/m-blue-1280.png)

![xDrive Monitor](screenshots/xdrive-1280.png)

| Theme | 1280×480 | 800×480 |
|---|---|---|
| Classic | [View](screenshots/classic-1280.png) | [View](screenshots/classic-800.png) |
| OEM Sport | [View](screenshots/oem-sport-1280.png) | [View](screenshots/oem-sport-800.png) |
| OEM Flat | [View](screenshots/oem-flat-1280.png) | [View](screenshots/oem-flat-800.png) |
| M Digital | [View](screenshots/m-digital-1280.png) | [View](screenshots/m-digital-800.png) |
| M Analog | [View](screenshots/m-analog-1280.png) | [View](screenshots/m-analog-800.png) |
| M Blue | [View](screenshots/m-blue-1280.png) | [View](screenshots/m-blue-800.png) |
| xDrive | [View](screenshots/xdrive-1280.png) | [View](screenshots/xdrive-800.png) |

## Installation and verification

1. Use a CIC system with CFW. Extract the ZIP to the root of the USB drive, preserving the `plugins/` directory structure.
2. Close both apps and keep the previous package for rollback. In the CFW manager, install Sport first and then xDrive from the same package. Restart CIC after both installations.
3. In **Vehicle Information**, open Sport Displays and select the first entry to start the gauges. For xDrive, open xDrive Live and select **Clutch gauges**.
4. With the vehicle stationary, check the readings, confirm that Back exits the display and watch for communication errors. End the session if the connection becomes unstable.

To roll back, reinstall both apps from the previous package in the same order and restart CIC.

## Testing and license

The expanded profile set passed Windows tests. The QNX build for SH4 succeeded. All five ELF files, 14 graphics assets and the USB package contents and checksums were verified. **The expanded profiles still await in-car CIC testing.** Previous vehicle results apply to the original D62M57A0 profile.

The original N57 Monitor is distributed under the PolyForm Noncommercial License 1.0.0. [License](LICENSE.md) · [Notices](NOTICE.md)
