<img src="screenshots/icon.png" width="96" alt="">

# Car Check

See why the check-engine light is on, in words, read from the car through a Bluetooth OBD-II adapter. For the [Mudita Kompakt](https://mudita.com/products/kompakt/) and other E Ink devices with Android 12 or later.

| | | | |
|---|---|---|---|
| ![Trouble codes](screenshots/01-codes.png) | ![A refused clear](screenshots/02-refused.png) | ![Live data](screenshots/03-live.png) | ![Freeze frame](screenshots/04-freeze.png) |

## Features

- **Trouble codes:** each with its meaning, and whether it is stored, pending or permanent.
- **Clearing codes:** tap twice; if the car refuses, it says why.
- **Live data:** engine speed, coolant, fuel trims, load and whatever else the car offers.
- **Freeze frame:** the engine as it was when the first stored code was set.
- **Vehicle information:** identity number and calibrations, where the car reports them.
- **Keep a record:** add a calendar reminder, or send the codes to Memo as a note.
- **Your units:** metric or US, with a dark mode.

Everything it does, in detail: [the guide](docs/GUIDE.md).

## Good to know

- Needs a Bluetooth ELM327 adapter, paired in the phone's Bluetooth settings first. Bluetooth Low Energy and Wi-Fi adapters are not supported.
- It reads the standard OBD-II codes. Airbags, ABS and other maker-specific systems are out of reach.
- Readings can be wrong. Do not rely on them for repairs or safety; have faults checked by a mechanic. Do not use it while driving.

## Install

Download [tenken.apk](https://github.com/wanderwildwood/tenken/releases/latest/download/tenken.apk) and open it on the phone. For updates, use [InkWell](https://github.com/kongeskog/inkwell) or [Obtainium](https://github.com/ImranR98/Obtainium).

## Privacy

It has no internet permission, so what the car says stays on the phone unless you press to hand the codes to your calendar or Memo. There is no account, no analytics and no crash reporting. The full list is in the [privacy policy](PRIVACY.md).

## Building

```
./gradlew assembleRelease
```

Without a signing key of your own in `signing/`, the APK comes out unsigned.

## Credits and license

After [AndrOBD](https://github.com/fr3ts0n/AndrOBD) by fr3ts0n, whose protocol library and tables of codes and readings, with their translations, it carries (GPL version 2 or later). Interface with Mudita's [MMD](https://github.com/mudita/MMD), icons from [Material Symbols](https://fonts.google.com/icons) (Apache 2.0).

[GPL-3.0-only](LICENSE). Questions and ideas: [Discord](https://discord.gg/UMW8yJg7dQ).
