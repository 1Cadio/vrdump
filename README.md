# V.Reader SD Cart Dumper

Dump (archive) VTech V.Reader cartridges to an SD card. Nothing is installed
on the console: it boots from the SD card, dumps the cart, and goes back to
normal when the card is removed.

## What you need

- A VTech V.Reader
- An SD card formatted as **FAT** or **FAT32** (not exFAT/NTFS)
- About 64 MB of free space on the card per cartridge

## Set up the card

Copy the `SDBoot` and `vrdump` folders to the top level of the SD card:

```
SD card
├── SDBoot\
│   └── SDBoot.bin
└── vrdump\
    ├── override
    └── dumps\
```

## Dump a cartridge

1. With the V.Reader **off**, insert the SD card.
2. Power on. The card must be in at power-on, or the console boots normally.
3. Wait for the normal menu and the **VRDUMP 1.4 READY** banner at the top of the screen.
4. Insert a cartridge. The banner shows progress; wait for **DONE**.
5. Swap carts to dump more, as long as there is space on the card.
6. Power off and move the card to your PC.

Dumps are in `vrdump\dumps\`:

- `<book name>.img`: the full cartridge image (about 64 MB)
- `<book name>.txt`: size, CRC32 and read-error count

`vrdump\log.txt` and `vrdump\boot.txt` record what happened, which is useful
if something goes wrong.

## Going back to normal

Power off and remove the card. The console's internal memory is never written,
so it starts exactly as before.

## If it doesn't work

- **The menu shows but there's no banner**: check that the card was inserted
  before power-on and that the `vrdump` folder is at the top level of the card.
- **Black screen**: power off, remove the card, and power on. The console is
  unchanged. Please report your console's firmware version.
- **"WRITE FAILED - CARD FULL?"**: move dumps off the card to make room.

## Compatibility

Tested on one V.Reader with the firmware from VTech's standard SD update.
Other firmware versions or regional models have not been tested yet.

## How it works

The V.Reader's built-in loader runs `SDBoot\SDBoot.bin` from the SD card at
power-on (this is how VTech's own SD updates work). This `SDBoot.bin` contains
a small boot stub and VTech's Linux kernel with one addition to its startup
files: a launcher that waits for the SD card and runs `vrdump\override`, the
dumper. The rest of the system (menu, books) runs normally from the console's
internal memory.

## Note

Only dump cartridges you own. Don't share dumps of commercial books.
