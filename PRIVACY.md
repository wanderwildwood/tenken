# Privacy

Last updated 29 December 2026.

Car Check reads what your car says about itself and never sends it anywhere, because it has
no way to send anything anywhere.

That is the whole policy. The rest of this page is the evidence for it, because a privacy
policy that cannot be checked is just a promise.

## One permission

`app/src/main/AndroidManifest.xml` declares exactly one:

```
android.permission.BLUETOOTH_CONNECT
```

That is what Android 12 asks of an app that talks to a device already paired with the
phone, and the adapter is exactly that. Pairing is done in the phone's own settings, so the
app never scans for devices and never asks for location, which scanning would need.

There is **no `INTERNET` permission**. Without it Android will not let the app open a
network connection, so nothing the car says can leave the phone even by accident, and no
promise from me is load-bearing.

## What happens to what the car says

It is turned into the words and numbers on the screen and then thrown away. The app keeps
no history, no log of codes or readings, and no file of any kind holding them — including
the car's identity number, which the vehicle information page shows and does not store.

After a scan, **Remind me** and **Keep in Memo** hand the codes to the calendar app or the
Memo app on the phone, if one is installed, and only when you press them. Nothing else
leaves the app, and Android's cloud backup is turned off for it (`allowBackup="false"`).

The only things written to storage are the adapter you chose (its Bluetooth name and
address), whether you want metric or US units, and whether you turned down the Bluetooth
permission, in `SharedPreferences` (see `CarViewModel.kt`), and whether dark mode is on
(`ui/DarkMode.kt`). When Home is installed, the app reads Home's dark mode switch, a yes or
no, and sends Home nothing.

## No analytics

No crash reporting, no telemetry, no advertising identifier, no third-party SDK of any
kind. The dependency list in `app/build.gradle.kts` is AndroidX, Jetpack Compose, Mudita's
MMD component library and AndrOBD's protocol library, which is in this repository as
source.

## Checking any of this for yourself

The source is here in full. If you would rather not read it:

```
aapt2 dump badging tenken.apk | grep uses-permission
```

That prints every permission the built app actually carries. It prints two lines:

```
uses-permission: name='android.permission.BLUETOOTH_CONNECT'
uses-permission: name='com.wanderwildwood.tenken.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION'
```

The first is the one described above. The second is not mine: AndroidX defines it
automatically for every app, it is signature-level and scoped to this package so only this
app can hold it, and it exists so a runtime-registered broadcast receiver is not exported
to other apps. It grants access to nothing.

There is no `INTERNET` in that list, which is the claim above without having to trust me.

## Diagnostics and safety

What the app shows is information read from your car's own computer through an adapter, and it
can be wrong. Do not rely on it for repairs or for safety decisions; have faults checked by a
mechanic. The app reads; the one thing it ever asks the car to change is clearing the codes, and
only when you tap Clear the codes twice. Do not use it while driving. The app is free software under the
GNU General Public License and comes with no warranty.

<!-- shared-about privacy section -->
## Who we are

Car Check is made by wander wildwood, an independent developer: one person, not a company. wander wildwood is the data controller for anything the app itself handles, and that is very little. Car Check keeps what you put in it on your phone and sends nothing to the developer, so the developer holds no data about you.

## How to contact us

Write to email@wanderthe.dev about your data, this policy or anything else. The same address is in the app, under About.

## Your rights

If you are in the EU, the EEA or the UK, the GDPR gives you the right to:

- see the personal data held about you (access)
- have it corrected (rectification) or deleted (erasure)
- limit how it is used (restriction)
- object to its use (objection)
- get a copy to take elsewhere (portability)
- withdraw your consent at any time, where something rests on it
- complain to a data protection supervisory authority, for example the one where you live

Similar laws elsewhere, such as the CCPA in California, give you the right to know, delete and correct, and to opt out of the sale or sharing of your data. Nothing from Car Check is sold or shared.

Since Car Check keeps what it stores only on your phone, you can exercise most of these rights yourself: choose another adapter or other units in Settings, clear the app's data in Android's settings, or uninstall the app, which deletes all of it. For anything you cannot do yourself, write to the address above.
<!-- /shared-about privacy section -->

<!-- shared-about legal section -->
## Legal basis (EU / EEA and UK)

The app gives the developer no personal data, so the developer needs no legal basis for it under the GDPR. What the app does on this phone, it does for you and for your own use.

## How long data is kept

What the app keeps on this phone stays until you delete it, clear the app's data in Android's settings or uninstall the app. Anything saved, shared or synced outside the app stays there until it is removed there.
<!-- /shared-about legal section -->
