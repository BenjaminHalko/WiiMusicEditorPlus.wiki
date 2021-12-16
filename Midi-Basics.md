# How to Design Midis
## Rules of Song Making
* No overlapping notes, unless they start at the same time in the case of a chord
  * Technically you can do this, it will just stop all other notes that are playing at the moment
* Time signature can't change
  * Again you can technically do this, Wii Music just won't recognize the new time signature
* Tempo must be the same throughout the song
* You need at least 2 tracks or else the Midi converter will crash

## Tracks
* **Track 1:** Melody
* **Track 2:** Harmony
* **Track 3:** Chords
* **Track 4:** Bass
* **Track 5:** Percussion 1
* **Track 6:** Percussion 2

## Custom Percussion
* Custom percussion can be started and stopped by placing a note with a pitch value of `126`
* You can add a percussion note by placing a note with the pitch value of `120`
  * Although most note pitches trigger a percussion note, for some reason Nintendo uses that pitch

## Handbell Harmony
Handbell Harmony songs are very tedious to replace, so don't expect them to work 100%

1. Create 16 separate tracks (or 5 if you know how to edit RSEQ files) in a midi editor of your choice. If you use FL Studio you will need to know how to edit RSEQ files.
  1b. Only use the 1st, 13th, 14th, 15th and 16th track (again, if you plan on editing the rseq, just use 5 tracks)

# Midi Editors:
Not all programs export midis in a way Wii Music can understand. These are the programs I know export midis correctly.

Although if you want, you can use any program then just import the midi into any supported program and hit save.

**For Beginners:** [Midi Editor](https://www.midieditor.org/index.php?category=download)

**For Advanced Users:** [Fl Studio](https://www.image-line.com/fl-studio-download/)

## Normalizing Midi

Midi normalizing is a feature that will try to fix any Wii Music midi problems automatically, which could remove the need to use a supported midi editor.

You can enable this option in the settings under `General/Song Editor`