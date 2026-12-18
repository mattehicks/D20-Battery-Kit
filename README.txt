D20 BATTERY KIT - QUICK START
=============================

A ready-to-play drum kit for the D20 electronic drum module, for Native
Instruments Battery 4: a Battery kit file plus 370 samples of the
MuldjordKit (a rock/metal acoustic kit), mapped to the notes the D20 sends.

What is in this repository
  kit/D20-Muldjord-Test.nbkt         Battery 4 kit file (19 cells)
  docs/CELL-MAP.txt                  cell number, MIDI note, drum, layers, folder
  docs/README-MuldjordKit-FreePats.txt   readme of the sample set (FreePats build)
  licenses/CC-BY-4.0-MuldjordKit.txt licence text of the samples
  ATTRIBUTION.txt                    who made the samples and what was changed

The samples (about 380 MB, 24-bit / 44.1 kHz stereo WAV) are NOT stored in git.
Download the four files MuldjordKit-D20-samples-part1of4.zip ... part4of4.zip from the
Releases page of this repository (about 300 MB in total).


QUICK START
-----------
1. Connect the D20's MIDI output to your PC with a MIDI-to-USB interface.
   The D20 sends MIDI on channel 10 (31250 baud). Windows lists the interface
   under its own name (the one used for testing showed up as "USB Midi").

2. Install Battery 4 (Native Instruments). The standalone application is enough.

3. Download all four sample zips (part1of4 to part4of4) from Releases and extract
   ALL of them into the same folder, so the 19 cell folders end up together, for example
       Documents\D20-Battery-Kit\MuldjordKit-D20\
   It contains 19 cell folders (01_Kick_n36 ... 19_SnareRest2_n68).

4. Copy kit\D20-Muldjord-Test.nbkt to
       Documents\Native Instruments\Battery 4\Kits\

5. Start Battery 4:
   - Preferences > Audio: choose your audio device (see AUDIO SETTINGS below).
   - Preferences > MIDI: enable the D20's MIDI interface as an input.
     Windows lets only ONE program open a MIDI input at a time, so close any
     other program that has it open (a MIDI monitor, a DAW).
   - Load the kit D20-Muldjord-Test from the kit browser.

6. If Battery reports missing samples, point it at the extracted
   MuldjordKit-D20 folder.
   NOTE: the kit file was saved on a machine where the samples were at
   G:\Battery-Kits\MuldjordKit-D20\ and it stores that location. It has NOT yet
   been tested from a different folder or PC. If the relink does not work,
   put the samples at that exact path (a drive letter G: is required) or open an
   issue.

7. Hit a pad. Each cell has up to 56 velocity layers, so soft and hard hits
   sound different.


NOTE MAP (kit cells)
--------------------
Note  Drum          Note  Drum
36    Kick          52    Crash R
38    Snare         55    Crash L
40    Snare rest    51    Ride R
42    Hi-hat closed 63    Ride L
60    Hi-hat open   64    Ride R bell
48    Tom 1         65    Ride L bell
45    Tom 2         66    China
43    Tom 3         67    Snare 2
61    Kick 2        68    Snare rest 2
62    Floor tom

Note 69 (pad 20) has no cell. Full table with layer counts: docs/CELL-MAP.txt.

Things to know
  - The hi-hat pedal (CC1) is ignored by this kit. Closed hat is note 42 and
    open hat is note 60.
  - The D20 built-in demo groove also plays notes 47, 49, 50, 57 and 58. The kit
    has no cells for those, so they are silent in Battery.


AUDIO SETTINGS (tested on one Windows 10 PC; yours may differ)
--------------------------------------------------------------
  - Glitchy audio, repeated 5 ms buzzes and frozen samples appeared with the
    Realtek ASIO driver at a 528-sample buffer. The same kit played clean on
    Windows WASAPI Shared (48000 Hz, 480 samples). If you get glitches, try
    WASAPI, or a different ASIO driver, before blaming the kit or the D20.
  - With WASAPI, Battery's output St 1/2 may be routed to a jack that is not
    plugged in (silent). Route it to your speakers or headphones in Battery's
    output settings.
  - Kit voices: a busy groove used 25 to 30 voices. Set the kit's voice limit to
    128 (the default of 32 is close to the ceiling).
  - Multiprocessor support: 16 cores was stable; the setting list goes to 16.
  - Loud hits reach full scale. Lower Battery's master level if you hear
    clipping.
  - USB sticks work: a FAT32 USB stick read fast enough in testing, but a local
    drive is the safer choice.


Sample licence and credit: see ATTRIBUTION.txt.
