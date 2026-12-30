# Tercet 1.0.5

Chord mode now works from an external MIDI keyboard, over USB, Bluetooth or TRS.

| Hardware | Package |
| --- | --- |
| M-VAVE FM-1 | `tercet-fm1-1.0.5.fwsc` |

Install it as an update, from <https://tercet.glamcoder.org/>. Presets, settings and backup files keep their formats.
Make a backup in the editor first, as before any update.

## Changes

- **Chords from MIDI IN.** With chord mode on, a note from a MIDI keyboard plays the same chord as a key of the FM-1: the root and
  scale, the held chord buttons and the voicing all apply. Before, it played the single note. Strum applies to the FM-1's keys only.
- **The chord goes to MIDI OUT.** The chord's other notes are sent out, so a keyboard that lights the notes it receives can show
  the chord. The note you play is not sent back.
- **One note-off for each of those notes**, when the last key that holds it is released, also when MIDI and FM-1 keys share notes, after
  a panic or All Sound Off, and when many notes end at once.
- **Bluetooth MIDI OUT** sends every message complete (no running status). This is meant for keyboards that lit single notes but
  not chords, such as the ROLI Piano M. It is not confirmed on the hardware yet.

The sound does not change.
