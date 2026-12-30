# BMW Sport Core xDrive for CIC

![BMW Sport Core xDrive](screenshots/showcase.png)

English · [Русский](README.ru.md)

**Sport 0.5.14.0 · xDrive 0.8.7**

**Users are responsible for all actions involving their vehicle.**

[Download the USB package](https://github.com/trayracord1-dotcom/BMW-Sport-Core-xDrive/releases/download/v0.5.14.0/BMW-Smart-Core-Stage-14-Auto-USB.zip) · [SHA-256 checksum](https://github.com/trayracord1-dotcom/BMW-Sport-Core-xDrive/releases/download/v0.5.14.0/SHA256SUMS.txt)

## Installation and controls

Use a BMW CIC system with CFW. Extract the ZIP to the root of the USB drive, preserving the `plugins/` directory. Close both apps and keep the previous package for rollback. In the CFW manager, install Sport first and then xDrive from the same package. Restart CIC. To roll back, reinstall both previous versions in the same order.

With the car parked, open **Vehicle Information** in the CIC main menu.

- **BMW Smart Sport Displays → BMW Smart Sport Displays** opens the gauges. Tilt the iDrive controller down for the next theme or up for the previous one. The six themes cycle in both directions. Press **Back** to exit.
- **BMW Smart xDrive Live → Clutch gauges** opens the transfer case display. Press **Back** to return to the list. Choose **Normal 200 ms**, **Fast 100 ms** or **Fallback 500 ms** in the list. Fast mode becomes available after 10 seconds of stable readings. A communication error switches polling to 500 ms. Select **Back** to close the list.

## Compatibility and readings

The apps select a profile from the controller identity. Windows tests covered 33 DDE and 37 DME profiles across 159 identities. Available readings depend on the ECU version. A dash indicates missing data.

- **Sport** shows RPM, torque, coolant, engine oil and transmission fluid temperatures. Power is calculated from RPM and torque. Boost is the difference between absolute intake pressure and atmospheric pressure. UBATT is available on D62M57A0.
- **Engine oil temperature** is available on supported DDE6 and DDE7 profiles, D70BX7A0, D72N47A0, D73N57E0, D75BX7A0 and petrol DME_BX8. The N20 with MEVD1724 provides RPM, torque, calculated power and coolant temperature.
- **F0** starts automatically in Sport on MSD80 (including variant 4131), MSV70, MSV80, MEVD17KW and MEVD176K. On these controllers, Sport clears and defines the F0 diagnostic block to read oil temperature. Disconnect other diagnostic clients before opening Sport. An F0 error stops polling that channel.
- **xDrive** shows requested and reported transfer case clutch locking torque in Nm for VGSG90, VGSG70 and LMV_01. FRONT/REAR is an estimate. The display shows 50/50 when inputs are insufficient.

## TC indicator

TC shows torque converter clutch status from the GS19D 0204/534C transmission controller's WK signal. It operates independently of the FRONT/REAR estimate.

| Appearance | Meaning |
|---|---|
| Yellow | Locked, WK=2 |
| Gray | Open (WK=0), regulating (WK=1) or a recent invalid reply |
| Outline only | No signal or the last reading is at least one second old |

OEM Flat uses a circle in place of the TC letters. OEM Sport omits the indicator. In xDrive it appears on the vehicle diagram.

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

## Testing and license

Windows tests passed with simulated replies, including nine F0 identities. The QNX SH4 build, five ELF files and USB package were verified. Automatic F0 startup still awaits testing on a physical DME and CIC.

The original N57 Monitor is distributed under the PolyForm Noncommercial License 1.0.0. [License](LICENSE.md) · [Notices](NOTICE.md)
