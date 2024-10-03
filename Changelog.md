# Changes

See links for more information/possible demonstrations

[3.7 Evolution](/Jojo-Schmitz/MuseScore/issues/638) - **New Feature**: Clone measures via new paste clone command  
[3.7 Evolution](/Jojo-Schmitz/MuseScore/issues/606) - **New Feature**: Commands: [Up/Down Chord] will now convert a range selection to a list-selection and function as a "Chord level selector".  
[3.7 Evolution](/Jojo-Schmitz/MuseScore/pull/599) - **New Feature**: Command: Voice cycle within range - quick filtering!  
[3.7 Evolution](/Jojo-Schmitz/MuseScore/pull/597) - **Enhancement**: Master Volume will be remembered and restored when starting application
***


[New Behavior(s)](/worldwideweary/MuseScore/pull/50): **Note Entry Mode allows for range-selection** and certain commands. Will be a means to Chord/Rest voice filtering in another feature.  
[New Behavior](/worldwideweary/MuseScore/pull/49): **Apply: Time Signatures** (palette) will afterwards have a valid ChordRest selected  
[New Behavior](/worldwideweary/MuseScore/pull/48): **Apply: Barlines** (palette) will apply at end of last measure when cursor has just entered into a new measure from note-entry.  
[New Behavior](/worldwideweary/MuseScore/pull/47): **An active slur** in note-entry will deactive if user performs a move-style command besides merely left/right.  
[New Command](/worldwideweary/MuseScore/pull/46): [**Add Pedal**] applies within and without note-entry via command or MIDI sustain pedal. _See PR for more details._  
[New Behavior](/worldwideweary/MuseScore/pull/46): **Hairpins** à la slurs during note-entry. _See PR for more details_.  
[Advanced Preference](/worldwideweary/MuseScore/pull/45): [**Command: Apply current palette element**] will close palettes if enabled. [**Command: Palette Search**] will, as usual, open it again  
[Command Alteration](/worldwideweary/MuseScore/pull/43): [**Go to previous measure/system**] now effective when input state has no selected ChordRest (default to voice-1 and perform command)  
[Personal Alteration](/worldwideweary/MuseScore/pull/44): [**Command: Voice 1**] activates _edit mode_ on an element with more than one grip-node   
[Command Alteration](/worldwideweary/MuseScore/pull/42): [**Voice 1-4**] will now also select that voice's note/rest, if any, in note-entry.  
...Additionally allow [**Voice 1**] & [**Voice 3**] to act as [**Voice 2**] & [**Voice 4**] if selection is already voice-1 or voice-3  
[New Command](/worldwideweary/MuseScore/pull/40): Shortcut to open Preferences Dialog  
[New Command](/worldwideweary/MuseScore/pull/41): [**Go to next/previous staff**] without traversing voices  
[Advanced Preference](/worldwideweary/MuseScore/pull/39): **Note Entry** - Allow for fifth upward/sixth downward, instead of fourth upward/fifth downward with [**Commands: Insert Note A-G**]  
[Advanced Preference](/worldwideweary/MuseScore/pull/38): User may disable vertical note dragging (pitch) with their mouse device  
[Advanced Preference](/worldwideweary/MuseScore/pull/37): Customizable nudge spacings for (ctrl) + arrow keys  
[New Command](/worldwideweary/MuseScore/issues/31): Master Command - Toggle visibility of all unprintable/invisible elements  
[New Command](/worldwideweary/MuseScore/issues/29): **Note Entry** - Add pitch (A-G) below  
[New Command](/worldwideweary/MuseScore/issues/35): **Note Entry** - Octave Shift (Quick mode for note entry: only use explicit alterations)  
[New Command](/worldwideweary/MuseScore/issues/27): Select All Similar in [same system] and [same staff]  
[Fix](/worldwideweary/MuseScore/issues/23): **Command** - Diatonic pitch up/down (Keep degree alterations)] absolutely keep accidentals, regardless of key-signature  
[Note Entry Behavior](/worldwideweary/MuseScore/issues/22): [**Command: Add interval**] will respect existing alterations of measure.  
...Additionally (_Personal preference_) , adding an octave interval will apply an existing courtesy alteration if one exists on its base pitch  
[User Control](/worldwideweary/MuseScore/issues/20):  Increase text line's dash width limit  
[Enhancement](/worldwideweary/MuseScore/issues/18): [**Command: Repeat**] while in **Note Entry** updated - chords separated by rests will also repeat  
[User Control](/worldwideweary/MuseScore/issues/16): **Advanced Preference** - Control over system bracket height  
[User Control](/worldwideweary/MuseScore/issues/33): **Advanced Preference** - Control over note-entry octave tendency  
[Enhancement](/worldwideweary/MuseScore/issues/14): Frames no longer require a range selection in order to be inserted from palette  
[Enhancement](/worldwideweary/MuseScore/issues/13): Select and enter into Edit Mode when inserting a Text Frame from palette automatically  
[Enhancement](/worldwideweary/MuseScore/issues/11): [**Command: Append measure(s)**] no longer loses previous score selection  
[Enhancement](/worldwideweary/MuseScore/issues/4): **Playback** - Onscreen Keyboard - Clear initial selection when initializing playback. Restore it at stop  
[Enhancement](/worldwideweary/MuseScore/issues/3): **Playback** - Clear initial score selection when starting playback, to be restored after stopping