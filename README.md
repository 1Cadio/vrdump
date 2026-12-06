# V.Reader SD Cart Dumper

Dump (archive) VTech V.Reader cartridges to an SD card. 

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

Power off and remove the card. Nothing is installed on the console, so it
starts exactly as before.

## If it doesn't work

- **The menu shows but there's no banner**: check that the card was inserted
  before power-on and that the `vrdump` folder is at the top level of the card.
- **Black screen**: power off, remove the card, and power on. The console is
  unchanged. Please report your console's firmware version.
- **"WRITE FAILED - CARD FULL?"**: move dumps off the card to make room.

## Compatibility

Tested on one V.Reader with the firmware from VTech's standard SD update.
Other firmware versions or regional models have not been tested yet.

## Safety
**I am NOT responsible for any damage that happens to your V.Reader or any other devices.**
The risk to the console is very low, but this is unofficial software tested on
only one V.Reader. Use it at your own risk.

What it does and doesn't touch:

- **The boot loader is never changed.** `SDBoot.bin` is loaded into RAM only.
  The console's built-in loader, which runs SD card files at power-on, stays
  exactly as it was.
- **Nothing is installed.** The dumper writes only to the SD card, and the
  cartridge is opened read-only. The rest of the system is VTech's normal
  software from internal memory, which saves settings and progress the same way
  it always does.
- **No hardware settings are changed.** There's no overclocking and no change
  to power or battery handling. The kernel is VTech's own, with one small
  launcher added.

What hasn't been tested:

- **Other firmware versions.** `SDBoot.bin` contains the Linux kernel from one
  VTech update. On a console with older or newer system software, the most
  likely result is that it boots normally, or boots without the banner. A
  mismatch causing problems with the menu or saved data is unlikely but hasn't
  been ruled out.
- **Other hardware revisions and regional models.**

If something goes wrong:

- **Black screen or no banner:** power off, remove the card, and power on.
- **The console misbehaves even without the card:** reinstall VTech's official
  SD-card firmware update. Because the boot loader is never changed, the
  console can always be restored this way.
- **Removing the card or turning off during a dump** only affects the dump
  file and the SD card, not the console.

## How it works

The V.Reader's built-in loader runs `SDBoot\SDBoot.bin` from the SD card at
power-on (this is how VTech's own SD updates work). This `SDBoot.bin` contains
a small boot stub and VTech's Linux kernel with one addition to its startup
files: a launcher that waits for the SD card and runs `vrdump\override`, the
dumper. The rest of the system (menu, books) runs normally from the console's
internal memory.

## Note

Only dump cartridges you own. Don't share dumps of commercial books.
