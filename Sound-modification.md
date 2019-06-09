Sonic '06 uses three different audio formats for it's sounds.

* CRI Middleware's ADX format
* Microsoft's XMA2 format
* SONY's ATRAC3 format

ADX is used only for sound effects and minor voice clips like Sonic's grunts, for example. XMA2 and ATRAC3 are both used for music and full voice clips for the Xbox 360 and PlayStation 3 respectively. Unfortunately, XMA2 has not been cracked properly as of yet, but ATRAC3 has been; therefore music replacement mods are possible for the PlayStation 3, but not the Xbox 360.

Changing these sounds is pretty simple, but if you're unfamiliar with the formats, then let this be a way to direct you. For sounds such as; system sounds, player grunts, object sounds and whatnot, see Method 1. For music tracks and voice clips, see Method 2.

Method 1: unpack `sound.arc` and navigate to `\common\sound\`. You'll find a series of CSB archives, these can be unpacked via CSB Studio. Once unpacked, you'll find some AIF directories which contain the ADX files. ADX files can be previewed using VLC Media Player or [foobar2000](https://www.foobar2000.org/) with the [vgmstream](https://www.foobar2000.org/components/view/foo_input_vgmstream) plugin.

Method 2: no ARCs will need to be unpacked for this. Click File and click Open SONIC THE HEDGEHOG (or Open Folder if you're using Free Mode). Navigate to your extracted ISO for Sonic '06 and select the folder containing either `default.xex` for the Xbox 360, or `PS3_DISC.SFB`, `PARAM.SFO` or `EBOOT.BIN` for the PlayStation 3. Locate the `xenon`/`ps3` folder and go to `\sound\`. There, you should see the sound files for music and in `\sound\event\` and/or `\sound\voice\`, you'll find the voice clips. You can use AT3 Studio to export the AT3 files as WAV files if you want to modify them in any standard sound production software. If you just want to import a WAV file and convert it to AT3, ensure that the sample rate is set to 48kHz (48000Hz) before exporting the WAV first so it doesn't produce an empty track.