# R36S starter guide

Community operator guide for the R36S / RetroSnap. Assumes ArkOS, EmulationStation, and RetroArch. This is not a manufacturer manual.

## In-game hotkeys

SELECT is the emulator modifier.

- SELECT + START, twice: exit the game and return to the menu.
- SELECT + X: open the RetroArch menu.
- SELECT + R1: quick save state.
- SELECT + L1: quick load state.
- SELECT + Left or SELECT + Right: change the save slot.
- FN + Volume up/down: brightness.
- Volume up/down: volume.
- Hold Power for 10 seconds: force reset. Emergency only.

FN is for hardware toggles on most OS images.

## Menu navigation

EmulationStation game lists. The menu uses Nintendo layout: A is right, B is down.

- A: select, launch, or confirm.
- B: back or cancel.
- START: main menu, including Quit and Shutdown.
- SELECT: view options or screensaver.
- Y: add the current game to favorites.
- X: pick a random game from the list.

If A and B feel swapped inside a game, the emulator may be using Xbox layout. Remap it in the RetroArch menu (SELECT + X).

## Safe shutdown

The OS writes metadata to the SD card. Using the power button as the quit command is a hard crash and can corrupt the card. It also often loses the in-game save, because that save is still in RAM.

1. Exit the game with SELECT + START, twice.
2. In the game list, press START to open the main menu.
3. Scroll to QUIT and press A.
4. Choose SHUTDOWN SYSTEM, not Restart. Confirm with A.
5. Wait until the screen is black and the green LED is off. Some OS versions leave it static.
6. Press Power once to cut battery power.

## Storage

- TF1, right side: OS slot. ArkOS only. Contains the BOOT and EASYROMS partitions. If Windows offers to format the card, do not format it.
- TF2, left side: optional game slot. ROMs only, usually exFAT. Games can be copied without touching the OS files.
- The stock SD card has a high failure rate, about two weeks in this guide. Clone it to a SanDisk or Samsung card immediately.

## Power and LEDs

- Red: charging.
- Off while plugged in: full, or the cable is disconnected.
- Blue: system on.
- Purple: on and charging.

Use a USB-A to USB-C cable and a 5V 1.5A or 5V 2A adapter. A computer USB port is slower and safe. Do not use USB-C to USB-C, PD fast charge, or a high-wattage phone brick. Do not charge while playing.

## Troubleshooting

- Black screen, light on: asleep or frozen. Tap Power once. If it stays frozen, hold Power for 10 seconds. If it keeps happening, check the `.dtb` files on the SD card and the battery charge.
- Lost save: the power button was probably used to quit. Exit with SELECT + START twice so the save is written to the card.
- Swapped A/B: Nintendo layout in the menu, Xbox layout in some emulators. Remap in RetroArch.
- No sound: check the volume wheel, reseat the headphones, and check that FN is not stuck.
