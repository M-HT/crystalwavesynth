# CrystalWave Synthesizer

CrystalWave Synthesizer made by [Crystal Semiconductor Corporation](https://en.wikipedia.org/wiki/Crystal_Semiconductor) is a [software synthesizer](https://en.wikipedia.org/wiki/Software_synthesizer) that was bundled with some sound cards.

This project uses a decompiled version of the synthesizer to build some tools (like Linux ALSA driver).

Differences from original code:

* original code has some bugs which are fixed in the decompiled version
* original code only uses 22050 Hz output rate, the decompiled version offers wider range of frequencies
* original code uses only one voice for every instrument, the decompiled version also uses second voice for instruments with two voices
  * if you want to hear only one voice then choose original mode instead of the default enhanced mode
* original code uses different rounding when converting floating point numbers to integer

The source code is released with [MIT license](https://spdx.org/licenses/MIT.html).

<hr/>

The projects consists of following parts:

* **synth**
  * Decompiled version of CrystalWave Synthesizer v2.30.
  * This allows using the software synthesizer on other *CPU* architectures (32-bit, 64-bit) and platforms.
* **cws_alsadrv**
  * Linux daemon which provides [ALSA](https://en.wikipedia.org/wiki/Advanced_Linux_Sound_Architecture) MIDI sequencer interface using *synth*.
  * It requires the CrystalWave Synthesizer datafile *cwcwtsmp.dat*.
* **cws_coredrv**
  * MacOS daemon which provides Core MIDI synthesizer using *synth*.
  * It requires the CrystalWave Synthesizer datafile *cwcwtsmp.dat*.
* **cws_winmidi**
  * Windows program which provides MIDI synthesizer using *synth*.
  * It does not create its own MIDI port, but connects to existing one - most likely a virtual loopback MIDI port.
  * It requires the CrystalWave Synthesizer datafile *cwcwtsmp.dat*.
  * Examples of programs which can create a virtual loopback MIDI ports:
    * Windows 11 (25H2 and later) with installed [MIDI Services](https://microsoft.github.io/MIDI/) Tools
    * [loopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html) (Windows 7 and later)
    * [Maple Virtual Midi Cable](https://web.archive.org/web/20090422020322/http://www.hurchalla.com/Maple_driver.html) (Windows 95/98/Me/2000/XP/Vista 32-bit)
    * [MIDI Yoke Next Generation](https://wp.hermannseib.com/?p=382&lang=en) (Windows 2000 and later)
    * [MIDI Yoke](https://www.midiox.com/myoke.htm) ( Windows 95/98/Me/NT4/2000/XP 32-bit)
* **cws_pcmconvert**
  * Tool to convert [Standard MIDI File](https://www.midi.org/specifications-old/item/standard-midi-files-smf) to *PCM* (*WAV* or *RAW*) using *synth*.
  * It requires the CrystalWave Synthesizer datafile *cwcwtsmp.dat*.
* **datafile**
  * CrystalWave Synthesizer datafile *cwcwtsmp.dat*
* **documentation**
  * MIDI implementation (unofficial)
* **conv2dll**
  * Program, which converts *cssynthx.vxd* (the software synthesizer itself) to *cssynthx.dll* by only modifying the file headers, without changing the software synthesizer code (except some necessary patches and fix for other frequencies).
  * The result is a 32-bit (x86) *DLL* usable on modern systems.
  * It's mainly useful to compare output with the decompiled version.

## Compilation

Use appropriate Makefile in *cws_alsadrv* / *cws_coredrv* / *cws_winmidi* / *cws_pcmconvert* to compile the programs.
