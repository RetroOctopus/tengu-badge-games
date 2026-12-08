# Tengu Badge Games

Games for the TenguCon 3.0 badge, built into its firmware. Flash this once and
the badge's main menu gets a **Games** item at the bottom. Pick a game, play,
and B takes you back. No SD card needed, and each game keeps its own save
inside the badge.

Made by RetroOctopus ("Will"): [RetroOctopus.com](https://retrooctopus.com),
[github.com/RetroOctopus](https://github.com/RetroOctopus).

## The games

| Game | What it is | Also on the SD card |
|---|---|---|
| **Tengu Crawler** | A side-view dungeon crawl: four floors of coloured doors, a boss at the bottom of each, and secrets for the curious. | [tengu-crawler](https://github.com/RetroOctopus/tengu-crawler) |
| **Tengu Invaders** | Space-Invaders-style: 60 waves, a bomb, an energy shield, and a giant tengu mothership every tenth wave. | [tengu-invaders](https://github.com/RetroOctopus/tengu-invaders) |

Each game's own repo has its README (controls and details) and its SD card
version, a `.elf` you can run from **Files** without flashing anything:

- [github.com/RetroOctopus/tengu-crawler](https://github.com/RetroOctopus/tengu-crawler)
- [github.com/RetroOctopus/tengu-invaders](https://github.com/RetroOctopus/tengu-invaders)

## Files

| File | Write at | What it does |
|---|---|---|
| `tengu_badge_games_update.bin` | `0x10000` | Replaces only the firmware. Keeps your nametag, chat settings, saved IR codes and hunt progress. **Use this one.** |
| `tengu_badge_games_full.bin` | `0x0` | The whole flash, for a badge that was erased or runs other firmware. **Wipes** your nametag, chat settings, IR codes and hunt progress. |

Everything else on the badge is the official firmware, unchanged: chat, IR
blaster, nametag, badge swap, LEDs, Phrack, Matrix, Files, Wi-Fi, sponsors and
the scavenger hunt.

The firmware has been tested on one badge (mine). Flashing is at your own risk;
step 1 is a backup so you can always go back.

## Flashing

You need esptool (`pip install esptool`) and a USB-C cable. Find the badge's port:
`COM3` or similar on Windows (Device Manager, Ports), `/dev/ttyACM0` on Linux,
`/dev/cu.usbmodem...` on macOS. Keep the badge switched on and **don't press its
buttons while esptool is working**. If the badge isn't found: hold BOOT, tap
RESET, release BOOT, and try again.

1. **Back up your badge** (the whole 16 MB flash, a few minutes):

   ```
   esptool --chip esp32s3 -p PORT read-flash 0 ALL my-badge-backup.bin
   ```

   If it stops with "Packet content transfer stopped", add `--no-stub` after
   `-p PORT` (slower, but reliable).

2. **Flash the update:**

   ```
   esptool --chip esp32s3 -p PORT write-flash 0x10000 tengu_badge_games_update.bin
   ```

   esptool checks what it wrote ("Hash of data verified"). Tap RESET, and
   **Games** is at the bottom of the main menu.

3. **To undo,** write your backup back:

   ```
   esptool --chip esp32s3 -p PORT write-flash 0x0 my-badge-backup.bin
   ```

   or flash the official `release/badge2026.bin` from
   [github.com/Maka8295/Badge2026](https://github.com/Maka8295/Badge2026)
   (a full image: it resets your settings).

The built-in games keep their own saves inside the badge, separate from the SD
card versions' save files, so they start fresh.

## For app makers: a save API

The firmware also gives every program one small save (up to 1 KB) in the
badge's own storage, which never shows in Files:

```c
int32_t badge_save_read(void *buf, int32_t len);         // bytes read, 0 if none yet, -1 on error
int32_t badge_save_write(const void *buf, int32_t len);  // len, or -1 on error
```

Each program gets its own slot, named after its file. A program that uses these
won't start on the official firmware, which doesn't have them.

## Credits and license

The games are by RetroOctopus ("Will"), MIT licensed.

The firmware is based on the official TenguCon 3.0 badge firmware, build
`69d9791`: [github.com/Maka8295/Badge2026](https://github.com/Maka8295/Badge2026).
Hardware by Jonathan Black; firmware by djnn, Claude and Jonathan. Licensed
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); this modified version
is shared under the same license. What was changed: a Games menu with the two
games built in, and the two save functions above.
