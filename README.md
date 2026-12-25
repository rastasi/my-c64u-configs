# My C64 Ultimate configs

Configuration presets for the Commodore 64 Ultimate: one `.cfg` file per use case, so the whole machine can be switched over at once instead of changing settings one by one.

Made on a **Starlight Edition** with firmware **1.2.1**.

## Presets

`_default.cfg` is the base. The table lists what each of the others does differently.

| File | For | Differences from `_default.cfg` |
| --- | --- | --- |
| `_default.cfg` | Everyday use | PAL, 1 MHz, DolphinDOS, 16 MB REU, two 6581 UltiSIDs in stereo (`$D400` + `$D420`) |
| `8580.cfg` | Music written for the 8580 | 8580 filter curve and combined waveforms on both UltiSIDs, rainbow case lights |
| `bbs.cfg` | Calling BBSes | 64 MHz with badlines off, both SIDs at `$D400` and centred, drive B on, `TCP_NODELAY` on |
| `dark.cfg` | Dark room | Case lights off, both SIDs at `$D400` and centred |
| `demo.cfg` | Demos | Stock Kernal and drive ROMs, no REU, louder digis, case and keyboard lights react to the SID |
| `dev.cfg` | Development | Stock Kernal and drive ROMs, SoftIEC drive on, Ultimate Ident and DMA services on |
| `game.cfg` | Games | WASD as joystick in port 2, no REU, both SIDs at `$D400` and centred, green case lights |
| `geos.cfg` | GEOS | Stock Kernal and drive ROMs, 1581 as drive A, drive B on, 512 KB REU |
| `music.cfg` | SID music | Louder digis, 8580 combined waveforms on the second UltiSID, rainbow case lights |
| `ntsc.cfg` | NTSC software | NTSC video and tape timing |
| `realdisk.cfg` | A real drive as device 8 | Like `retro.cfg`, with the emulated drive A moved to device 9 |
| `retro.cfg` | The authentic feel | Stock Kernal and drive ROMs, no REU, audible drive and tape sounds, orange case lights |
| `turbo.cfg` | Speed | 48 MHz with badlines off |

## Usage

1. Copy the files to the machine, for example to `SD/_CONFIG`. With the FTP service enabled:

   ```sh
   for f in *.cfg; do curl -T "$f" ftp://<c64u-address>/SD/_CONFIG/; done
   ```

2. Select a `.cfg` file in the file browser of the Ultimate menu and load it.

Save your own configuration first: loading a preset replaces your current settings.

## Before you use them

- **ROM files are not included.** The presets refer to these by name, and you have to supply them yourself:
  - Kernal: `DD26TTG.bin` (a customised DolphinDOS Kernal)
  - Drives: `C1541_DOLPHINDOS26UL.bin`, `JiffyDOS_1541-II.bin`, `JiffyDOS_1571D.bin`, `JiffyDOS_1581.bin`
  - The presets with stock drive ROMs use `1541.rom`, `1571.rom` and `1581.rom`
- **Check the network settings.** The files contain my host name (`C64U`) and static addresses (`192.168.2.x`).
- **Check the model.** `C64U Model` is set to `Starlight Edition`.

## The power LED on the Starlight Edition

The power LED follows the **Keyboard Lighting** settings, not `LED Select Top` / `LED Select Bot`. If the keyboard lights are off, so is the power LED. That is why every preset keeps the keyboard at a dim, fixed white, even `dark.cfg`. The exception is `demo.cfg`, where it reacts to the SID.

## License

[MIT](LICENSE)
