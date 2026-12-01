# Buildroot patch: Raspberry Pi 5 boot partition

<!-- This file was partially generated using Claude Code using the chat session at:
     Link to chat session (issue #16): https://claude.ai/code/cshk_01CSAPnxDBboMaxHaJjdAn7c8T4sFdVoroq8wMccpHTtHo -->

[0001-board-raspberrypi-set-the-FAT-hidden-sectors-of-the-boot-partition.patch](0001-board-raspberrypi-set-the-FAT-hidden-sectors-of-the-boot-partition.patch) is the one change our Pi 5 needed to boot a Buildroot image. It changes four lines of `board/raspberrypi/genimage.cfg.in`:

- `offset = 1M` puts the boot partition at sector 2048 instead of sector 1.
- `extraargs = "-h 2048"` makes `mkfs.fat` write that offset into the FAT boot sector's "hidden sectors" field. genimage builds `boot.vfat` as a separate file, so without `-h` the field is 0.

Upstream still has the problem: `board/raspberrypi/genimage.cfg.in` is unchanged on Buildroot master (`d0d9249957`, 2026-11-30) and in 2026.08.2, and genimage 20 (the version Buildroot uses) does not set the field itself.

## Why only this

Our first fix for issue #1 changed three things at once: the card layout and FAT boot sector, an extra device tree (`bcm2712-d-rpi-5-b.dtb`) and the firmware overlays. On 2026-11-21 we took each one out again on the board ([test record](../pi5-buildroot-bringup.md#test-record-2026-11-21)):

| Card | Boots? |
|---|---|
| All three changes | yes |
| Without the extra device tree | yes: the firmware loads `bcm2712d0-rpi-5-b.dtb`, which `raspberrypi5_defconfig` already builds |
| Without the overlays | yes |
| Buildroot's layout (boot partition at sector 1, hidden sectors 0) | no |
| Our working card with only the hidden-sectors field set to 0 | no |

So Buildroot's Pi 5 support was fine apart from this one field.

## Apply and test

```sh
cd buildroot                      # a clone of Buildroot master
git am /path/to/0001-board-raspberrypi-set-the-FAT-hidden-sectors-of-the-boot-partition.patch
make raspberrypi5_defconfig && make
dd if=output/images/sdcard.img bs=1 skip=$((2048*512 + 0x1C)) count=4 2>/dev/null | od -An -tu4    # prints 2048
```

Write `output/images/sdcard.img` to a card and boot the Pi 5. A good boot shows a login prompt on the console; the failure shows no login and a slow green, red LED pattern.

To try the layout without a full build, `scripts/pi5-bringup/stock-layout-image.sh <buildroot/output> <out-dir> <patched genimage.cfg.in> <name>` repacks the files of an existing build with any genimage template in about a second.

Before sending: replace `sam@example.com` in the `From:` and `Signed-off-by:` lines with your address, then `git send-email` to buildroot@buildroot.org with the Raspberry Pi maintainers from `utils/get-developers` on copy.

## What was tested

- On the board (Pi 5 Model B Rev 1.1, bootloader EEPROM 2026-05-11), 2026-11-21: the five cards in the table above. Booted means the Pi answered on Ethernet and the root filesystem was mounted; failed means no answer for 100 s and a root filesystem mount count of 0, read on a PC afterwards.
- On the build PC, 2026-11-30: the patched template applied to Buildroot master, and an image laid out by it from our build's files. Its boot partition starts at sector 2048, and the hidden-sectors field reads 2048.
- **Not yet tested:** booting a card laid out by the patched template (see below). No full `raspberrypi5_defconfig` build of master with the patch. No older Raspberry Pi models, which share this template and so get the same 1 MiB offset.
