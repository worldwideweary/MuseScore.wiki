# Changes

See links for more information/possible demonstrations

[3.7 Evolution](/Jojo-Schmitz/MuseScore/issues/638): **New Feature**: Clone measures via new paste clone command  
* **[Updated](/worldwideweary/MuseScore/pull/82)**: Clone an entire score (including before & after frames)   

[3.7 Evolution](/Jojo-Schmitz/MuseScore/issues/606): **New Feature**: Commands: [Up/Down Chord] will now convert a range selection to a list-selection and function as a "Chord level selector".  
[3.7 Evolution](/Jojo-Schmitz/MuseScore/pull/599): **New Feature**: Command: Voice cycle within range - quick filtering!  
    ◦◦◦ [Voice cycle](/worldwideweary/MuseScore/pull/66): **Updates** and demonstrations  
[3.7 Evolution](/Jojo-Schmitz/MuseScore/pull/597): **Enhancement**: Master Volume will be remembered and restored when starting application
***

TODO: Gotta categorize things better in here

[Enhancement](/worldwideweary/MuseScore/pull/131): **Hairpins:** New style to begin/end on stem-position of chords called "Piano style"  
[Enhancement](/worldwideweary/MuseScore/pull/128): **Text Lines with centered/broken text:** brackets/end-text/centered text follow line-angle  
[Enhancement](/worldwideweary/MuseScore/pull/128): **Note Anchor Lines:** Can attach to a single notehead for default vertical line positioning  
[Status Bar](/worldwideweary/MuseScore/pull/101): **Search Function:** Always show at bottom-right of status-bar  
[New Behavior](/worldwideweary/MuseScore/pull/87): **Timeline Change**: Allow navigating to rehearsal marks during playback state  
[New Behavior](/worldwideweary/MuseScore/pull/87): **Timeline Change**: Provide option to compress layout of rehearsal marks to be contiguous horizontally for easy navigation  
[New Behavior](/worldwideweary/MuseScore/pull/92): **Command: Next/Prev System**: Allows to move through frames  
[New Behavior](/worldwideweary/MuseScore/pull/86): **Command: Add Pitch**: Can be applied en masse upon a range/list selection  
[New Behavior](/worldwideweary/MuseScore/pull/85): **String Number Text**: Effectively enforce string number upon linked tablature    
[New Behavior](/worldwideweary/MuseScore/pull/76): **Change default behavior**: Always move entire chord in [_edit mode with horizontal arrows_] instead of only when chord has one notehead    
[New Behavior](/worldwideweary/MuseScore/pull/75): **Command: Increase/Decrease Active Duration** Now also *applies* when 1) not in note-entry (same as double/half) and also 2) in note-entry *with an active range-selection*, making a stronger viable alternative to the Double/Half command pair  
[New Behavior](/worldwideweary/MuseScore/pull/74): **Playback Cursor Positioning** - Advanced preferences to bring cursor to stop position automatically, or reset to original position. Also allow note-entry command to bring score selection to playback cursor when stopping playback  
[Note Entry](/worldwideweary/MuseScore/pull/71): **Apply Palette: Clef**: will be placed behind note-entry cursor rather than score selection, streamlining the note entry process    
[Note Entry](/worldwideweary/MuseScore/pull/70): **Voice-2**: Advanced Preference option to force voice-2 under voice-1 during note-entry  
[Note Entry](/worldwideweary/MuseScore/pull/70): **Command: Reset input octave to default**: demands next entry to be within initial state for octal placement. [**Cycle voice filter**] will trigger this if no range-selection is active within note-entry mode.  
[Enhancement](/worldwideweary/MuseScore/pull/73): **Command: Open Measure Properties Dialogue** and set default focus on measure offset  
[Enhancement](/worldwideweary/MuseScore/pull/72): **Play Panel**: Auto-focus onto Master Volume when activating/showing panel  
[Enhancement](/worldwideweary/MuseScore/pull/69): **Empty Images**: via "Add Image" shortcut - acts as a visual-only aleatoric box (frames + background color)  
[Enhancement](/worldwideweary/MuseScore/pull/62): **Hairpins** are appropriately selected when first placing onto score. 4.x looks to be okay here, but not <= 3.6.2  
[New Behavior](/worldwideweary/MuseScore/pull/68): **Copy/Paste**: Tempo texts can be copied/pasted in bulk via list-selection (vis. copying Harmony texts)  
[New Behavior](/worldwideweary/MuseScore/pull/67): **Note Entry: Backspace** will delete entire chords, and back-track through rests to previous chord   
[New Behavior](/worldwideweary/MuseScore/pull/61): **Note Entry** (_Rhythm Mode_): Untoggle augmentation when changing duration. Also autofill tuplets and move forward  
[New Behavior](/worldwideweary/MuseScore/pull/59): **Harmony Texts**: [_Ctrl+Enter_] will vertically stack a new chord with underline properties to ease achieving a "polychord" look  
[Playback Cursor](/worldwideweary/MuseScore/pull/56): **Z-Order** (Advanced Preference) can be altered to draw behind all score elements or overlay them  
[Playback Cursor](/worldwideweary/MuseScore/pull/56): **Personal change**: Cursor is slightly thinner. Note-Entry cursor is slightly more opaque than default 3.6.2  
[Playback Cursor](/worldwideweary/MuseScore/pull/56): **Move by beat** (Advanced Preference) instead of "continually" or per-segment by default  
[Playback Cursor](/worldwideweary/MuseScore/pull/56): **Move by measure** (Advanced Preference) similar to musescore.com during playback  

[Measure Properties](/worldwideweary/MuseScore/pull/146): **Score Layout: ChordRests**: Option to automatically center when ChordRest fills entire measure  
[Engraving](/worldwideweary/MuseScore/pull/100): **Score Layout: Ties**: Personal changes  
[Engraving](/worldwideweary/MuseScore/pull/99): **Score Layout: Slurs**: Personal changes  
[Engraving](/worldwideweary/MuseScore/pull/97): **Score Layout: Slurs**: Extension between systems will span to end of last barline like 3.6.2  
[Engraving](/worldwideweary/MuseScore/pull/96): **Score Layout: Staccatos**: Closer to beam-side  
[Engraving](/worldwideweary/MuseScore/pull/120): **Score Layout: Noteheads**: Behind Staff and Behind Ledger Lines as options (for coloring purposes)  
[Engraving](/worldwideweary/MuseScore/pull/112): **Parentheses**: Consider ledger lines and augmentation dots during layout  
[Engraving](/worldwideweary/MuseScore/pull/122): **Score Layout: H/V/T-Frames**: keep rectangular frames of texts within the confines of the layout frame  
[Engraving](/worldwideweary/MuseScore/pull/107): **Braces/Brackets**: Layout outside of margins instead of inside (viz. MS4)  
[Engraving](/worldwideweary/MuseScore/pull/132): **Accidentals**: specific changes that tighten certain situations. _see PR for details_  
[Engraving](/worldwideweary/MuseScore/pull/133): **Tuples**: updated slope and positioning layout for personal reasons. _see PR for details_  
[Engraving](/worldwideweary/MuseScore/pull/134): **Articulations**: > accents closer to noteheads @ 0.00sp from score-settings  
[Engraving](/worldwideweary/MuseScore/pull/134): **Articulations**: fixed erroneously receiving slight stem-size offset with mirrored notes on chord  
[New Behavior](/worldwideweary/MuseScore/pull/112): **Articulations**: Can be applied when articulation(s) are selected  

[Engraving](/worldwideweary/MuseScore/pull/134): **Key Signatures**: C Major courtesy naturals at end of system will also show at beginning of new system  
[Layout](/worldwideweary/MuseScore/pull/111): **Visibility**: accidental of note will toggle visibility when its notehead's visibility is toggled  

[Advanced Preference](/worldwideweary/MuseScore/pull/122): **Layout: Text Lines**: allow to omit adding text lines to linked staves when applied to main staff  



### Color Options
[Color Option](/worldwideweary/MuseScore/pull/118): **Override Colors**: alter many default coloring options without touching score properties  
[Color Option](/worldwideweary/MuseScore/pull/117): **Invisible Elements** color control    
[Color Option](/worldwideweary/MuseScore/pull/117): **ScoreView: Fade-out** via invisible-color overlay when score/program doesn't have focus  
[Color Option](/worldwideweary/MuseScore/pull/122): **Palette Items**: can follow Override All color and Paper Color for foreground/background  
[Enhancement](/worldwideweary/MuseScore/pull/119): **Mouse Hover Highlighting**: color is user-defined + hovering updates the accessibility toolbar  

### Toolbar
+ [Enable/Disable playback while editing](/Jojo-Schmitz/MuseScore/pull/423) 
+ [Enable/Disable mouse note-entry](/Jojo-Schmitz/MuseScore/pull/330)
+ [Toolbar Drop-down](/worldwideweary/MuseScore/pull/138): **Override Colors**: provide easy access to override and other coloring options without requiring advanced preferences dialogue 
+ [Toolbar Drop-down](/worldwideweary/MuseScore/pull/139): **Various Options**: quick access to enable/disable various options program-wide

### Fingering Text
[New Behavior](/worldwideweary/MuseScore/pull/60): **Fingering Text Entry**: upgrades for faster entry (auto forward, tabbing, chord skipping)  
[Enhancement](/worldwideweary/MuseScore/pull/115): **Fingering Text**: Begin fingering entry on next note if starting on a rest  
[Enhancement](/worldwideweary/MuseScore/pull/115): **Fingering Text**: Adv. Pref to always use single-voice layout algorithm  
[Enhancement](/worldwideweary/MuseScore/pull/115): **Fingering Text**: When autoplace is off, place text right above notehead  
[New Command](/worldwideweary/MuseScore/pull/115): **Fingering Text**: Toggle visibility for all fingerings  
[Modified Command](/worldwideweary/MuseScore/pull/115): **Beam style**: shortcuts can affect fingering placement as LH-Guitar style vs normal  

### Text lines
[Text Line Option](/worldwideweary/MuseScore/pull/140): **En Passant Visibility**: temporarily make visible a text-line during its tick span during playback (if invisible), otherwise highlight it. An advanced preference can disable honoring this attribute.  
[Painting Behavior](/worldwideweary/MuseScore/pull/52): [**grip nodes**] and [**text cursor**] are drawn after score elements are drawn (on top in edit mode)  
[New Behavior(s)](/worldwideweary/MuseScore/pull/55): [**next/prev measure**] will maintain current track if that track contains a chord/rest in next/prev measure  
[New Behavior(s)](/worldwideweary/MuseScore/pull/55): [**next measure**] will take user to the last chord-rest if already in last measure, instead of doing nothing (3.6.2)  
[New Behavior(s)](/worldwideweary/MuseScore/pull/50): **Note Entry Mode allows for range-selection** and certain commands. Will be a means to Chord/Rest voice filtering in another feature.   
[New Behavior](/worldwideweary/MuseScore/pull/49): **Apply: Time Signatures** (palette) will afterwards have a valid ChordRest selected  
[New Behavior](/worldwideweary/MuseScore/pull/48): **Apply: Barlines** (palette) will apply at end of last measure when cursor has just entered into a new measure from note-entry.  
[New Behavior](/worldwideweary/MuseScore/pull/47): **An active slur** in note-entry will deactive if user performs a move-style command besides merely left/right.  
[New Behavior](/worldwideweary/MuseScore/pull/46): **Hairpins** à la slurs during note-entry. _See PR for more details_.  
[Command Alteration](/worldwideweary/MuseScore/pull/43): [**Go to previous measure/system**] now effective when input state has no selected ChordRest (default to voice-1 and perform command)  
[Command Alteration](/worldwideweary/MuseScore/pull/44): [**Command: Voice 1**] activates _edit mode_ on an element with more than one grip-node  
[Command Alteration](/worldwideweary/MuseScore/pull/42): [**Voice 1-4**] will now also select that voice's note/rest, if any, in note-entry.  
...Additionally allow [**Voice 1**] & [**Voice 3**] to act as [**Voice 2**] & [**Voice 4**] if selection is already voice-1 or voice-3  


[Advanced Preference](/worldwideweary/MuseScore/pull/123): **Allow disabling Alt-Menu shortcuts** to allow for more access to Alt-modifier keyboard commands  
[Advanced Preference](/worldwideweary/MuseScore/pull/89): **Allow highlighting rests, lyrics, and more**: similar to highlighting noteheads while in Playback state  
[Advanced Preference](/worldwideweary/MuseScore/pull/80): **Lasso** - Don't require shift-key to begin lasso dragging, at the expense of no score-dragging  
[Advanced Preference](/worldwideweary/MuseScore/pull/45): [**Command: Apply current palette element**] will close palettes if enabled. [**Command: Palette Search**] will, as usual, open it again  
[Advanced Preference](/worldwideweary/MuseScore/pull/39): **Note Entry** - Allow for fifth upward/sixth downward, instead of fourth upward/fifth downward with [**Commands: Insert Note A-G**]  
[Advanced Preference](/worldwideweary/MuseScore/pull/38): **Mouse dragging**: user may disable vertical note-dragging (pitch) for safety purposes or whatever  
[Advanced Preference](/worldwideweary/MuseScore/pull/37): Customizable nudge spacings for (ctrl) + arrow keys  
[Advanced Preference](/worldwideweary/MuseScore/pull/123): **Allow IJKL letters to affect node movement** to align with personal preference of using IJKL for up/down/left/right  


[New Command](/worldwideweary/MuseScore/pull/135): **Export MIDI (automatically)**: separate files for each part, with no dialogues  
[New Command](/worldwideweary/MuseScore/pull/110): **Select previous slur from position**: Select nearest slur behind current selection/note-entry position  
[New Command](/worldwideweary/MuseScore/pull/90): **Next/Prev Rehearsal Mark**: Two sets of commands for playback state and regular navigation, like with next/prev measure  
[New Command](/worldwideweary/MuseScore/pull/46): [**Add Pedal**] applies within and without note-entry via command or MIDI sustain pedal. _See PR for more details._  
[New Command](/worldwideweary/MuseScore/pull/114): [**Convert Range Selection to List Selection**]. [**Alternatively: Cycle through elements**] such as stem/accidental/beam/flag  
[New Command](/worldwideweary/MuseScore/pull/40): Shortcut to open Preferences Dialog  
[New Command](/worldwideweary/MuseScore/pull/41): [**Go to next/previous staff**] without traversing voices  
[New Command](/worldwideweary/MuseScore/issues/31): Master Command - Toggle visibility of all unprintable/invisible elements  
[New Command](/worldwideweary/MuseScore/issues/29): **Note Entry** - Add pitch (A-G) below  
[New Command](/worldwideweary/MuseScore/issues/35): **Note Entry** - Octave Shift (Quick mode for note entry: only use explicit alterations)  
[New Command](/worldwideweary/MuseScore/issues/27): Select All Similar in [same system] and [same staff]  
[New Command](/worldwideweary/MuseScore/pull/112): **Select next/previous beat + Add next/previous beat to range-selection**  
[Note Entry Behavior](/worldwideweary/MuseScore/issues/22): [**Command: Add interval**] will respect existing alterations of measure.  
...Additionally (_Personal preference_) , adding an octave interval will apply an existing courtesy alteration if one exists on its base pitch  
[Note Entry Behavior](/worldwideweary/MuseScore/issues/113): [**Command: Add interval**] if entry-position is on a rest, a new chord will be made with a pitched note based on the interval from the previous chord (may be of help in heavy ledger-line domains)

[User Control](/worldwideweary/MuseScore/issues/20):  Increase text line's dash width limit  
[User Control](/worldwideweary/MuseScore/issues/16): **Advanced Preference** - Control over system bracket height  
[User Control](/worldwideweary/MuseScore/issues/33): **Advanced Preference** - Control over note-entry octave tendency (top or bottom note of previous chord decides next entry position)

[Enhancement](/worldwideweary/MuseScore/issues/18): [**Command: Repeat**] while in **Note Entry** updated - chords separated by rests will also repeat  
[Enhancement](/worldwideweary/MuseScore/issues/14): Frames no longer require a range selection in order to be inserted from palette  
[Enhancement](/worldwideweary/MuseScore/issues/13): Select and enter into Edit Mode when inserting a Text Frame from palette automatically  
[Enhancement](/worldwideweary/MuseScore/issues/11): [**Command: Append measure(s)**] no longer loses previous score selection  
[Enhancement](/worldwideweary/MuseScore/issues/4): **Playback** - Onscreen Keyboard - Clear initial selection when initializing playback. Restore it at stop  
[Enhancement](/worldwideweary/MuseScore/issues/3): **Playback** - Clear initial score selection when starting playback, to be restored after stopping  
[Enhancement](/worldwideweary/MuseScore/pull/104): **Grips**: Allow navigating through grip-nodes via 1-4 numerics instead of only tabbing  
[Enhancement](/worldwideweary/MuseScore/pull/102): **Text Lines**: Allow texts to receive separate color from line via Element Color.  
[Enhancement](/worldwideweary/MuseScore/pull/122): **Playback**: Allow navigating to beginning of measure by mouse-clicking on staff lines rather than requiring note/rest selection  
[Enhancement](/worldwideweary/MuseScore/pull/137): **Page Settings Dialog*: Fix awkward single-digit entry and decrease step-size  
[Advanced Preference](/worldwideweary/MuseScore/pull/122): **ScoreView: Playback/Navigation**: Retain current system as top/first with uniform top border spacing


[Personal Behavior](/worldwideweary/MuseScore/pull/95): **Layout breaks**: Only apply to end of range-selection, not before also  
[Fix](/worldwideweary/MuseScore/pull/105): **Layout - Arpeggios**: When cross-staffing via Ctrl+Down, keep appropriate layout  
[Fix](/worldwideweary/MuseScore/pull/101): **Status Bar: Show characters**: More glyphs show normally when reading from text-base  
[Fix](/worldwideweary/MuseScore/pull/79): **Piano Roll Editor**: Make "Change Playback Length" default view (like in 3.6.2)  
[Fix](/worldwideweary/MuseScore/pull/54): **Note Entry**: Tying while in voice 2-4 could skip to next chord/rest, wherever that may be, instead of moving to the next logical input position.  
[Fix](/worldwideweary/MuseScore/issues/23): **Command**: Diatonic pitch up/down (Keep degree alterations) absolutely keeps accidentals, regardless of key-signature  
[Fix](/worldwideweary/MuseScore/issues/9): **Inspector: Textline** inspector no longer clears itself when clicking into the text edit fields for **begin/continue/end**   
[Fix](/worldwideweary/MuseScore/pull/94): **Playback**: Seeking due to move-functions is more stable (No visual jitter)  
[Fix](/worldwideweary/MuseScore/pull/94): **Playback**: Highlighted notes no longer occasionally linger/hang when user navigates during playback  

**Crash Fixes**:  
[Fix](/worldwideweary/MuseScore/pull/53): Slur crash when dragging a segment on a different system after first selecting the previous segment (didn't seem to happen in 3.6.2 but in 3.x later)


TODO: Update text here to reflect changes of 112

[File Save](/worldwideweary/MuseScore/pull/112): **Save As**: applies a new timestamp for creation date instead of keeping the original  
[File Save](/worldwideweary/MuseScore/pull/81): **Save As**: If suffix non-existent during save dialog, default to compressed .MSCZ format instead of error message  
[File Save](/worldwideweary/MuseScore/pull/112): **Save**: includes new date tag for _last saved_ separate from creation date  
[Updated Command](/worldwideweary/MuseScore/pull/112): **Exchange Voice Commands**: no longer require range-selection, but will apply to measure with a single element selection  
[Updated Command](/worldwideweary/MuseScore/pull/112): **Oldschool apply-accidentals**: now will allow removal if applied when already existing  
[Updated Command](/worldwideweary/MuseScore/pull/112): **Full Measure Rest** less restrictive requirements to perform  
[Updated Command](/worldwideweary/MuseScore/pull/136): **Pitch Up/Down** transposes accompanied Harmony & Key-Signatures within a range selection without note-entry  
