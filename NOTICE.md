# VXT Web — notice and credits

VXT Web is an independent, original Web Audio implementation of a touch-first
synth that follows the signal path and HD editor of the **VXT Emulator** by
zerosize-audio:

- https://github.com/zerosize-audio/vxt (GPL-3.0)
- The HD editor pages, parameter names, ranges, module lists (analog waves,
  COSM / MFX / chorus / reverb types), matrix source and destination names, and
  the monochrome + orange visual language follow vxt's editor and are used
  under the GNU General Public License, version 3 or later.

VXT Web is licensed under **GPL-3.0-or-later**. See `LICENSE`.

## What VXT Web is not

- It does **not** include, run or emulate Roland firmware, the V-Synth XT OS,
  or any Roland samples, waveforms, patches or artwork. The original VXT
  Emulator runs your own Roland OS package in an emulator; that is not
  possible or allowed to be redistributed here, so VXT Web is a standalone
  synth model instead.
- All PCM wavetable waveforms, effects, arpeggio patterns and the 28 factory
  patches in VXT Web are original and were made for this project.
- V-Synth is a trademark of Roland Corporation. This project is not affiliated
  with or endorsed by Roland or by zerosize-audio.

## MIDIWeb

MIDIWeb Browser / MIDIWeb Player is made by 5of12 (https://midiweb.app).
VXT Web uses only standard Web MIDI and Web Audio and the optional
`window.midiweb.openBluetoothMIDI()` button.
