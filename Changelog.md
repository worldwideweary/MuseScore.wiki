# Changes

See links for more information/possible demonstrations

[3.7 Evolution](/Jojo-Schmitz/MuseScore/issues/638): **New Feature**: Clone measures via new paste clone command  
* **[Updated](/worldwideweary/MuseScore/pull/82)**: Clone an entire score (including before & after frames)   

[3.7 Evolution](/Jojo-Schmitz/MuseScore/issues/606): **New Feature**: Commands: [Up/Down Chord] will now convert a range selection to a list-selection and function as a "Chord level selector".  
[3.7 Evolution](/Jojo-Schmitz/MuseScore/pull/599): **New Feature**: Command: Voice cycle within range - quick filtering!  
    ◦◦◦ [Voice cycle](/worldwideweary/MuseScore/pull/66): **Updates** and demonstrations  
[3.7 Evolution](/Jojo-Schmitz/MuseScore/pull/597): **Enhancement**: Master Volume will be remembered and restored when starting application
***






### Hairpins:

+ [New Behavior](/worldwideweary/MuseScore/pull/46): **à la slurs** during Note Entry. _See PR for more details_.  
+ [New Style](/worldwideweary/MuseScore/pull/131): Allow to begin/end on stem-position of chords, called "Piano style"  
+ [Enhancement](/worldwideweary/MuseScore/pull/62): Will be appropriately selected when first placing onto score to have correct Inspector options






### Text Lines
 
+ [New Property](/worldwideweary/MuseScore/pull/128): Text may be horizontally centered on line and may also break through line for empty background  
+ [Enhancement](/worldwideweary/MuseScore/pull/128): End text + Centered Begin text + Hooks follow line angles (arrow-lines work well, etc)   
+ [Enhancement](/worldwideweary/MuseScore/pull/128): **Note Anchor Lines** can be placed upon a single notehead, and by default will be a straight vertical line  
+ [Advanced Preference](/worldwideweary/MuseScore/pull/122): **Layout: Text Lines**: allow to omit adding text lines to linked staves when applied to main staff  
+ [New Property](/worldwideweary/MuseScore/pull/140): **En Passant Visibility**: temporarily make visible a text-line during its tick span during playback (if invisible), otherwise highlight it. Advanced preference may disable honoring the attribute  
+ [New Command](/worldwideweary/MuseScore/pull/46): [**Add Pedal**] applies within and without note-entry via command or MIDI sustain pedal. _See PR for more details._  
+ [Enhancement](/worldwideweary/MuseScore/pull/102): **Text Lines**: Allow texts to receive separate color from line via Element Color.  






### Status Bar

+ [Score Progress](/worldwideweary/MuseScore/pull/210): Show loading/relayout/saving/and midi rendering  progress bars of scores in status bar. When loading, user can press Escape to cancel the action. Also manifests during Restore Session on the Splash Screen.  
+ [Information](/worldwideweary/MuseScore/pull/198): Show final midi velocity on selected/hovered note  
+ [Search Function](/worldwideweary/MuseScore/pull/101): will always show at bottom-right of status bar. Enter/Return is required to complete search 
+ [Enhancement](/worldwideweary/MuseScore/pull/119): show _page number_, _current out of total measures_, and _relative/absolute measure_  






### Timeline

+ [Enhancement](/worldwideweary/MuseScore/pull/87): Allow navigating to rehearsal marks during playback state  
+ [Option](/worldwideweary/MuseScore/pull/87): Allow compressing layout of rehearsal marks to be horizontally contiguous for easy navigation  






### Navigation

+ [Search Functionality](/worldwideweary/MuseScore/pull/210): **Search by tick**: for debugging purposes, user can type numerator / (forwardslash) denominator to go to a specific tick area in score          
+ [New Alternative Toolbar Icon](/worldwideweary/MuseScore/pull/208): **Goto Empty Trailing Measure**      
+ [Updated Command](/worldwideweary/MuseScore/pull/92): **Next/Prev System**: Allows to move through frames  
+ [Advanced Preference](/worldwideweary/MuseScore/pull/38): **Mouse dragging**: user may disable vertical note-dragging (pitch) for safety purposes or whatever  
+ [New Command](/worldwideweary/MuseScore/pull/90): **Next/Prev Rehearsal Mark**: Two sets of commands for playback state and regular navigation, like with next/prev measure  
+ [New Command](/worldwideweary/MuseScore/pull/40): **Open Preference Dialog** shortcut  
+ [New Command](/worldwideweary/MuseScore/pull/41): [**Go to next/previous staff**] without traversing voices  
+ [New Command](/worldwideweary/MuseScore/pull/114): [**Convert Range Selection to List Selection**]. [**Alternatively: Cycle through elements**] such as stem/accidental/beam/flag  
+ [New Command](/worldwideweary/MuseScore/issues/27): Select All Similar in [same system] and [same staff]  
+ [New Command](/worldwideweary/MuseScore/pull/112): **Select next/previous beat + Add next/previous beat to range-selection**  
+ [Enhancement](/worldwideweary/MuseScore/pull/122): **Playback**: Allow navigating to beginning of measure by mouse-clicking on staff lines rather than requiring note/rest selection  
+ [Enhancement](/worldwideweary/MuseScore/pull/164): **Next/Prev System**: Now works in Playback State  
+ [New Behavior](/worldwideweary/MuseScore/pull/176): **View: Floating**: Now shows as one continuous vertical page  






### Layout

+ [New Attribute](/worldwideweary/MuseScore/pull/213): **Vertical and Text Frames**: "Bind to Next System" to allow requiring to be laid-out with its following system, which may be another frame or a musical system. Useful to bypass the need for hardcoded page breaks.    
+ [Enhancement](/worldwideweary/MuseScore/pull/195): **Crossbeams/Articulations/Fingering**: Cross-staffing should now have more correct default positionings without requiring manual adjustment      
+ [Enhancement](/worldwideweary/MuseScore/pull/85): **String Number Text**: Effectively enforce string number upon linked tablature    
+ [Measure Properties](/worldwideweary/MuseScore/pull/146): **ChordRests**: Allow to automatically center within measure when ChordRest duration fills entire measure  
+ [Personal Alteration](/worldwideweary/MuseScore/pull/100): **Ties**  
+ [Personal Alteration](/worldwideweary/MuseScore/pull/99): **Slurs**  
+ [Personal Alteration](/worldwideweary/MuseScore/pull/97): **Slurs**: Extension between systems will span to end of last barline like 3.6.2  
+ [Personal Alteration](/worldwideweary/MuseScore/pull/96): **Staccatos**: Closer to beam-side  
+ [Advanced Preference](/worldwideweary/MuseScore/pull/120): **Noteheads**: Allow drawing behind staff and behind ledger-lines (for coloring purposes)  
+ [Enhancement](/worldwideweary/MuseScore/pull/112): **Parentheses**: Consider ledger-lines and augmentation dots during layout  
+ [Personal Alteration](/worldwideweary/MuseScore/pull/122): **Layout Frames**: keep rectangular frames of texts within the confines of the layout frame  
+ [MSS4](/worldwideweary/MuseScore/pull/107): **Braces/Brackets**: Layout outside of margins instead of inside (viz. MSS4)  
+ [Enhancement](/worldwideweary/MuseScore/pull/132): **Accidentals**: specific changes that tighten certain situations. _see PR for details_  
+ [Personal Alteration](/worldwideweary/MuseScore/pull/133): **Tuples**: updated slope and positioning layout. _see PR for details_  
+ [Enhancement](/worldwideweary/MuseScore/pull/134): **Articulations**: > accents closer to noteheads @ 0.00sp from score-settings  
+ [Enhancement](/worldwideweary/MuseScore/pull/134): **Articulations**: fixed erroneously receiving slight stem-size offset with mirrored notes on chord  
+ [Enhancement](/worldwideweary/MuseScore/pull/170): **Articulations**: less further away from slurs, and layout before slurs.  
+ [Personal Alteration](/worldwideweary/MuseScore/pull/134): **Key Signatures**: C Major courtesy naturals at end of system will also show at beginning of new system  
+ [User Control](/worldwideweary/MuseScore/issues/20): **Textline's dash-width limit** is increased  
+ [Advanced Preference](/worldwideweary/MuseScore/issues/16): **System bracket height** control  
+ [Enhancement](/worldwideweary/MuseScore/pull/164): **Rectangular Text Frames**: No longer "force" certain ratios  








### Edit Mode/Editing

+ [New Behavior](/worldwideweary/MuseScore/pull/216): **Text Frames**: Automatic Wordwrapping + a "Hardcode" command to convert into literal linebreaks for being able to be used in other versions of MuseScore that don't have this feature.  
+ [New Behavior](/worldwideweary/MuseScore/pull/211): **Curly Quotes**: Automatically replace quotes with curly quotes. If undesired, use CtrL+'/" for vertical slabs    
+ [New Behavior](/worldwideweary/MuseScore/issues/183): **Edit Mode**: Visual cue now represents active edit-mode upon a note/rest  
+ [Enhancement](/worldwideweary/MuseScore/pull/76): **Change default behavior**: Always move entire chord in [_edit mode with horizontal arrows_] instead of only when chord has one notehead  
+ [Enhancement](/worldwideweary/MuseScore/pull/52): [**Grip Nodes**] and [**Text Cursor**] are drawn _after_ score elements are drawn (so as to guarantee visibility)  
+ [Command Alteration](/worldwideweary/MuseScore/pull/44): [**Voice 1**] activates _edit mode_ when an element with more than one grip-node is selected. _For personal preference due to using TAB for Voice-1 command._  
+ [Advanced Preference](/worldwideweary/MuseScore/pull/37): Customizable nudge spacings for (ctrl) + arrow keys  
+ [Advanced Preference](/worldwideweary/MuseScore/pull/123): **Allow IJKL letters to affect node movement** to align with personal preference of using IJKL for up/down/left/right  
+ [Enhancement](/worldwideweary/MuseScore/issues/13): Automatically select and enter into Edit Mode when inserting a Text Frame from palette
+ [Enhancement](/worldwideweary/MuseScore/pull/104): **Grips**: Allow navigating through grip-nodes via 1-4 numerics instead of only tabbing  
+ [Enhancement](/worldwideweary/MuseScore/pull/168): **Ctrl+Delete**: Allow deleting next word via ctrl+delete (like ctrl+backspace)  








### Playback

+ [Fix](/worldwideweary/MuseScore/issues/186): **Two Note Tremolos:** The on-score highlighting of tremolos is now corrected and precise       
+ [Advanced Preference](/worldwideweary/MuseScore/pull/74): **Cursor Positioning**: Allow bringing cursor to stop position automatically, or reset to original position instead.  
+ [Updated Command](/worldwideweary/MuseScore/pull/74): **Cursor Positioning**: **Enter Note-Entry** command will bring score selection to playback cursor when stopping playback  
+ [Advanced Preference](/worldwideweary/MuseScore/pull/89): **Allow highlighting rests, lyrics, and more**: similar to highlighting noteheads while in Playback state  
+ [Advanced Preference](/worldwideweary/MuseScore/pull/56): **Playback Cursor: Z-Order** can be altered to draw behind all score elements or overlay them  
+ [Alteration](/worldwideweary/MuseScore/pull/56): **Playback Cursor**: Slightly thinner. Note-Entry cursor is slightly more opaque than default 3.6.2  
+ [Advanced Preference](/worldwideweary/MuseScore/pull/56): **Cursor: Move by beat** instead of "continually" or per-segment by default  
+ [Advanced Preference](/worldwideweary/MuseScore/pull/56): **Cursor: Move by/highlight entire measure** similar to musescore.com's playback highlighting  
+ [Enhancement](/worldwideweary/MuseScore/issues/4): **Onscreen Keyboard** clears initial selection when initializing playback. Restore it at stop  
+ [Enhancement](/worldwideweary/MuseScore/issues/3): **Score Selection** clears initial selection when starting playback, to be restored after stopping  
+ [Advanced Preference](/worldwideweary/MuseScore/pull/122): **ScoreView: Playback & Navigation**: Retain current system as top/first with uniform top border spacing  
+ [Enhancement](/worldwideweary/MuseScore/pull/175): **ScoreView: Playback & Navigation**: Automatically reset MIDI Input when starting playback. This will help if MIDI device turned off/on before playing. 
+ [Enhancement](/worldwideweary/MuseScore/pull/204): **ScoreView: Playback & Navigation**: Automatically reset MIDI Input when starting playback is now contingent upon an advanced preference so it can be turned on or off depending on user's need, since it can introduce a slight lag on activation of playback, which may be tolerable or not depending on context.  


### Note Entry (...and some navigation...)

+ [New Behavior(s)](/worldwideweary/MuseScore/pull/171): **Note Entry Auto Switch Mode**: Rhythm and Repitch mode act as one now. Rhythm first, then Repitch, all without needing to change modes. There are some extra enhancements involved to speed up entry: See PR for details.  
+ [New Behavior(s)](/worldwideweary/MuseScore/pull/50): **Note Entry Mode allows for range-selection** and certain commands. Will be a means to Chord/Rest voice filtering in another feature. 
+ [Enhancement](/worldwideweary/MuseScore/pull/67): **Backspace** will delete entire chords, and back-track through rests to previous chord   
+ [Advanced Preference](/worldwideweary/MuseScore/pull/70): Option to force Voice-2 under Voice-1 during note entry  
+ [New Command](/worldwideweary/MuseScore/pull/70): **Reset input octave to default**: demands next entry to be within initial state for octal placement. [**Command: Cycle voice filter**] will trigger this if no range-selection is active within note-entry mode.  
+ [New Command](/worldwideweary/MuseScore/pull/73): **Open Measure Properties Dialogue**: (usually had by right-click menu of a measure)
+ [Enhancement](/worldwideweary/MuseScore/pull/73): **Open Measure Properties Dialogue**: Default focus on measure offset spin-box    
+ [Updated Command](/worldwideweary/MuseScore/pull/75): **Increase/Decrease Active Duration**: Now also *applies* when 1) not in note-entry (same as double/half) and also 2) in note-entry *with an active range-selection*, making a stronger viable alternative to the Double/Half command pair  
+ [Advanced Preference](/worldwideweary/MuseScore/pull/61): **Rhythm Mode**: Allow to untoggle augmentation dot when changing duration. 
+ [Efficiency](/worldwideweary/MuseScore/pull/61): **Rhythm Mode**: Autofill tuplets and move forward to next entry position
+ [Efficiency](/worldwideweary/MuseScore/pull/112): **Articulations**: Can be applied when articulation(s) are selected  
+ [Efficiency](/worldwideweary/MuseScore/pull/111): **Visibility**: accidental of note will toggle visibility when its notehead's visibility is toggled  
+ [Updated Command](/worldwideweary/MuseScore/pull/86): **Add Pitch**: Can be applied en masse upon a range/list selection  
+ [New Behavior(s)](/worldwideweary/MuseScore/pull/55): [**next/prev measure**] will maintain current track if that track contains a chord/rest in next/prev measure  
+ [New Behavior(s)](/worldwideweary/MuseScore/pull/55): [**next measure**] will take user to the last chord-rest if already in last measure, instead of doing nothing (3.6.2)  
+ [Advanced Preference](/worldwideweary/MuseScore/pull/45): Allow [**Command: Apply current palette element**] to close palettes if enabled. [**Command: Palette Search**] will open it again as usual  
+ [New Behavior](/worldwideweary/MuseScore/pull/49): **Apply Palette: Time Signatures**  will afterwards have a valid ChordRest selected  
+ [New Behavior](/worldwideweary/MuseScore/pull/48): **Apply Palette: Barlines**  will apply at end of last measure when cursor has just entered into a new measure from note-entry.  
+ [Efficiency](/worldwideweary/MuseScore/pull/71): **Apply Palette: Clef**: will be placed behind note-entry cursor rather than score selection, streamlining the note entry process  
+ [Efficiency](/worldwideweary/MuseScore/issues/14): **Apply Palette: Frame**: no longer require a range-selection in order to be inserted (will use current selected element for measure)  
+ [Efficiency](/worldwideweary/MuseScore/issues/188): **Apply Palette: Jumps & Markers**: no longer require a range-selection in order to be inserted (will use current selected element for measure)  
+ [Updated Command](/worldwideweary/MuseScore/pull/112): **Apply Palette Item**: no longer require a user-defined shortcut when focused in palette, but will work with Return/Enter  (Also merged into MS4)
+ [Updated Command](/worldwideweary/MuseScore/pull/112): **Exchange Voice Commands**: no longer require range-selection, but will apply to measure with a single element selection  
+ [New Behavior](/worldwideweary/MuseScore/pull/47): **Active Slur in Note Entry**: will de-active if user performs a large move command (e.g. next measure)  
+ [Command Alteration](/worldwideweary/MuseScore/pull/43): [**Go to previous measure/system**] now effective when input state has no selected ChordRest (defaults to voice-1 and then performs command)  
+ [Command Alteration](/worldwideweary/MuseScore/pull/42): [**Voice 1-4**] will also select that voice's note/rest, if any, in note-entry.  
+ [Command Alteration](/worldwideweary/MuseScore/pull/42): [**Voice 1-4**] allows [**Voice 1/2**] & [**Voice 3/4**] to toggle back and forth to only need two shortcuts instead of four  
+ [Advanced Preference](/worldwideweary/MuseScore/issues/33): **Note-entry octave tendency** control (top or bottom note of previous chord decides next entry position)  
+ [Advanced Preference](/worldwideweary/MuseScore/pull/39): **Octave placement**: allow for fifth upward/sixth downward, instead of fourth upward/fifth downward with [**Commands: Insert Note A-G**]  
+ [New Command](/worldwideweary/MuseScore/pull/110): **Select previous slur from position**: Select nearest slur behind current selection/note-entry position  
+ [New Command](/worldwideweary/MuseScore/issues/29): **Note Entry** - Add pitch (A-G) below  
+ [New Command](/worldwideweary/MuseScore/issues/35): **Note Entry** - Octave Up/Down (Quick mode for note entry: only use explicit alterations)  
+ [Enhancement](/worldwideweary/MuseScore/issues/22): [**Command: Add interval**] will respect existing alterations of measure.  
...Additionally (_Personal preference_) , adding an octave interval will apply an existing courtesy alteration if one exists on its base pitch  
+ [Command Alteration](/worldwideweary/MuseScore/issues/113): [**Command: Add interval**] if entry-position is on a rest, a new chord will be made with a pitched note based on the interval from the previous chord (may be of help in heavy ledger-line domains)
+ [Enhancement](/worldwideweary/MuseScore/issues/18): [**Command: Repeat**] while in **Note Entry** updated - chords separated by rests will also repeat  
+ [Enhancement](/worldwideweary/MuseScore/issues/11): [**Command: Append measure(s)**] no longer loses previous score selection  
+ [Updated Command](/worldwideweary/MuseScore/pull/112): **Oldschool apply-accidentals**: now will allow removal if applied when already existing  
+ [Updated Command](/worldwideweary/MuseScore/pull/136): **Pitch Up/Down** transposes accompanied Harmony & Key-Signatures within a range selection without note-entry  
+ [Updated Command](/worldwideweary/MuseScore/pull/112): **Full Measure Rest** less restrictive requirements to perform  
+ [Updated Command](/worldwideweary/MuseScore/pull/170): **Backspace** will delete a range-selection  
+ [Updated Command](/worldwideweary/MuseScore/pull/170): **Backspace**: can now erase line-segments, also while in edit-mode  
+ [New Behavior](/worldwideweary/MuseScore/pull/170): **Range Selection Extending**: Left-wise will omit pre-grace notes when landing on the parent note. Pulling-back to the right will include them.  
+ [New Behavior](/worldwideweary/MuseScore/pull/170): **Note-Entry (Repitch)**: [Go to Previous Measure] if issued immediately after a large gap of skipped rests will come back to the last repitched measure instead of the previous measure of where it jumped to.  
+ [New Behavior](/worldwideweary/MuseScore/pull/170): **Note-Entry (Repitch)**: (Tentative) If Note Entry Cursor is at same position as Score Selection, the octave-pitch calculation will be based on its top-note's octave and not the previous chord's top-note. This can be a time-saver if used intelligently, or counter-productive depending. Should probably make this behavior optional.  
+ [New Behavior](/worldwideweary/MuseScore/pull/170): **Note-Entry (Repitch)**: Allow for slurs to extend like in Step Time Entry  
+ [New Behavior](/worldwideweary/MuseScore/pull/170): **Note-Entry (Repitch)**: [Cmd: Double/Half Duration] (for corrective action) will consider the score selection's duration, not the note-entry toggle duration  
+ [Enhancement](/worldwideweary/MuseScore/pull/170): **Note-Entry**: after contracting/extending a slur, activating note-entry will give a more appropriate position.  
+ [New Behavior](/worldwideweary/MuseScore/pull/170): **Remove Measure**: Previous rest will be selected rather than afterwards,  mainly because of the possibility of e.g. being at the end of a system and having vertical boxes afterwards and not wanting to jump forward to get to the next measure.  
+ [New Behavior (initially odd)](/worldwideweary/MuseScore/pull/170): **Note-Entry + Range Selection)**: : [next/prev measure] will bring note entry position to the (inclusive) beginning/end of the range, while regular [next/prev chord] will position outside of the range.  
+ [New Behavior](/worldwideweary/MuseScore/pull/170): **Note-Entry + Range Selection**: Allow extending range via [Shift+Left Click] while retaining current voice.  
+ [New Behavior (initially odd)](/worldwideweary/MuseScore/pull/170): **Note-Entry + Range Selection)**: When performing octave shift, it will be a "quick octave" (only explicit accidentals will exist), whereas regular range-selection (no note-entry) will do the default octave shift commands.  
+ [New Command](/worldwideweary/MuseScore/pull/170): **Next Articulation**: May be useful to grab an articulation that needs its direction changed quickly instead of relying on the [next/prev element] command when there are many notes/whatever else  
+ [New Behavior](/worldwideweary/MuseScore/pull/170): **Rhythm Entry: Backspace**: quickly convert [the most recent duration entered] into a rest while not changing note-entry position. Note: user should usually convert to rests during Repitch phase.  
+ [New Behavior](/worldwideweary/MuseScore/pull/170): **Slur Nudging**: Slurs will only rebase anchors with larger Ctrl+Left/Right  
+ [New Behavior](/worldwideweary/MuseScore/pull/170): **Score View: Slur Extending**: When new system is reached, update view to follow. Also applies to other Spanners. Especially useful for when needing to "Select Slur" command to get the slur of a previous system in order to extend it to another system and see what's going on while doing it.  
+ [New Command](/worldwideweary/MuseScore/pull/170): **Select next slur from position**: which can be defined with "S" (default slur function), so user can have Alt+S for [Select previous slur], and only once a slur is selected, "S" can move to the next slur. Also selects other segment lines like Pedals and Crescendos  
+ [Command Alteration](/worldwideweary/MuseScore/pull/170): **Select previous/next slur**: When a particular spanner-type besides a slur is selected, these commands will keep that type honored and find the next/prev one of that type, e.g. a pedal line.  
+ [Experimental](/worldwideweary/MuseScore/pull/210): **Alternative Color to all elements outside of current/active measure**: only happens in note-entry and playback if advanced preference color is customized.  





### Play Panel

+ [Enhancement](/worldwideweary/MuseScore/pull/72): Auto-focus onto Master Volume when activating/showing panel  
+ [Enhancement](/worldwideweary/MuseScore/pull/175): Retain positioning/showing between Application sessions  









### Other Commands / Program Changes
 
+ [New Command](/worldwideweary/MuseScore/issues/196): **Cycle Notehead Scheme**: switch between Normal/Movable Solfeggio/Pitch name notehead schemes with a shortcut: allows for multiples with range selection     
+ [New Feature](/worldwideweary/MuseScore/issues/196): **Solfeggio Noteheads**: mode information is taken into account for "movable do". Numerical interval noteheads are desired, but that requires a peculiar font update that I haven't included yet into the repository: it's a hack to switch them out from regular solfeggio instead of being able to have an extra option.      
+ [New Feature](/worldwideweary/MuseScore/issues/200): **Workspaces**: store most advanced preferences into the workspaces. Things like different color overrides and whatever else that has been added into this series are included    
+ [New Feature](/worldwideweary/MuseScore/pull/171): **Stop Watch**: Help time duration of using the program for whatever reason: located on status bar.  
+ [Enhancement](/worldwideweary/MuseScore/pull/69): **Empty Images**: via "Add Image" shortcut - acts as a visual-only aleatoric box (frames background color)  
+ [Advanced Preference](/worldwideweary/MuseScore/pull/123): **Allow disabling Alt-Menu shortcuts** to allow for more access to Alt-modifier keyboard commands  
+ [Advanced Preference](/worldwideweary/MuseScore/pull/80): **Lasso** - Don't require shift-key to begin lasso dragging, at the expense of no score-dragging  
+ [New Command](/worldwideweary/MuseScore/issues/31): Master Command - Toggle visibility of all unprintable/invisible elements  
+ [Enhancement](/worldwideweary/MuseScore/pull/137): **Page Settings Dialog**: Fix awkward single-digit entry and decrease step-size  
+ [Personal Behavior](/worldwideweary/MuseScore/pull/95): **Layout breaks**: Only apply to end of range-selection, not before also  
+ [Enhancement](/worldwideweary/MuseScore/pull/152): **Annotation**: Option to draw a text-line (with arrow-head) free-hand anywhere in the score  
+ [Enhancement](/worldwideweary/MuseScore/pull/152): **Annotation**: Option to draw a rectangle (highlite or empty options) free-hand anywhere in the score  
+ [Enhancement](/worldwideweary/MuseScore/pull/157): **Program Start**: Option to automatically restore previous session if program quit unexpectedly instead of prompting  
+ [Advanced Preference](/worldwideweary/MuseScore/pull/175): **Cmd: Fullscreen**: Option to make invisible the file menu + Toolbars + File tabs  






### Palettes

+ [Enhancement](/worldwideweary/MuseScore/issues/180): Measure numbers can be manually applied to show on a particular measure  
+ [Efficiency](/worldwideweary/MuseScore/issues/190): **Frame texts**: can be applied to a frame (needs user to save particular palette items first) rather than needing to use shortcuts/menu commands    







### Fretboard Diagrams

+ [Enhancement](/worldwideweary/MuseScore/issues/162): Preview Playback (mouse click)  
+ [Enhancement](/worldwideweary/MuseScore/issues/162): Playback in score (must have an attached Chord Symbol + Play Enabled)  
+ [Enhancement](/worldwideweary/MuseScore/issues/162): Negative fret-offsets for stronger playback control  
+ [Enhancement](/worldwideweary/MuseScore/issues/162): Horizontal layout manifests in Inspector for editing purposes 
+ [Enhancement](/worldwideweary/MuseScore/issues/162): Optional Fret guides following standard guitar formation  
+ [Enhancement](/worldwideweary/MuseScore/issues/162): Optional Automatic Interval + Note Name display
+ [Enhancement](/worldwideweary/MuseScore/issues/162): Square is now a circled dot which serves as Root definition  
+ [Enhancement](/worldwideweary/MuseScore/issues/162): Optional Barre can be "slur-style"  
+ [Enhancement](/worldwideweary/MuseScore/issues/162): Show notes on Onscreen Keyboard when selected  
+ [Enhancement](/worldwideweary/MuseScore/issues/163): Custom Cmd:[Range-to-List] will move from Fretboard to Chord Symbol (since alt+arrow doesn't select it)  







### Copy/Paste

+ [New Behavior](/worldwideweary/MuseScore/pull/68): Tempo texts can be copied/pasted in bulk via list-selection (vis. copying Harmony texts)  







### Chord Symbols

+ [New Behavior](/worldwideweary/MuseScore/pull/59): **_Ctrl+Enter_** will vertically stack a new harmony text with underline properties to ease achieving a "polychord" look. Update: Apparently MSS4 has since gotten something built in to do this now







### Color Options

+ [Advanced Preference](/worldwideweary/MuseScore/pull/117): **ScoreView: Fade-out Overlay** via invisible-color when score/program loses focus  
+ [Enhancement](/worldwideweary/MuseScore/pull/119): **Mouse Hover Highlighting**: color is user-defined + hovering updates the accessibility toolbar based on hovered-over element
+ [Advanced Preference](/worldwideweary/MuseScore/pull/118): **Override Colors**: alter many default coloring options without touching score properties  
+ [Advanced Preference](/worldwideweary/MuseScore/pull/117): **Invisible Elements** color control    
+ [Advanced Preference](/worldwideweary/MuseScore/pull/122): **Palette Items**: can follow Override All color and Paper Color for foreground/background  






### Toolbar Icons


+ [New Toolbar](/worldwideweary/MuseScore/pull/204): **Alternative Actions Toolbar**: Allows for more built-in commands to be manifest in toolbar area. Just need to add an icon and can bind to a shortcut command. Some examples include: Export, Reload, Toggle Keyboard, Reset Stretch, Reset Rhythm, Edit Style, etc.       
+ [New Command](/worldwideweary/MuseScore/issues/198): **Toggle Debug Options**: Skylines/Bounding Boxes/Segment Shapes/Broken Measures will show/unshow. When enabled, ticks as integers will also manifest in the status bar  
+ [New Command](/worldwideweary/MuseScore/issues/191) [Update](/worldwideweary/MuseScore/pull/215): **Reload Score**: Advanced preference allows either to discard any changes or save automatically without prompt, and then reload current score. Default is automatic discard, so this can be dangerous (suggestion: use toolbar only without shortcut).      
+ [Enable/Disable playback while editing](/Jojo-Schmitz/MuseScore/pull/423) 
+ [Enable/Disable mouse note-entry](/Jojo-Schmitz/MuseScore/pull/330)
+ [Toolbar Drop-down Menu](/worldwideweary/MuseScore/pull/138): **Override Colors**: provide easy access to override and other coloring options without requiring advanced preferences dialogue 
+ [Toolbar Drop-down Menu](/worldwideweary/MuseScore/pull/139): **Various Options**: quick access to enable/disable various options program-wide  
+ [Toolbar Drop-down Menu](/worldwideweary/MuseScore/pull/176): **File Tools: View/Zoom Options**: super-minimum sized if vertically oriented to save on horizontal spacing.  




### Fingering Text

+ [Enhancement](/worldwideweary/MuseScore/issues/193): **Grace Notes*: Fingering edit mode will traverse grace notes  
+ [Enhancement](/worldwideweary/MuseScore/pull/179): **LH Guitar Style*: Above/Below ('x') will change from left-side to right-side  
+ [Enhancement](/worldwideweary/MuseScore/pull/60): **Upgraded Entry Mode**: for faster entry (auto-forward, tabbing, & chord skipping)  
+ [Enhancement](/worldwideweary/MuseScore/pull/115): Begin fingering entry on next note if starting on a rest  
+ [Advanced Preference](/worldwideweary/MuseScore/pull/115): Allow to force using single-voice layout algorithm all the time  
+ [New Behavior](/worldwideweary/MuseScore/pull/115): **Autoplace**: when off, place text right above notehead  
+ [New Command](/worldwideweary/MuseScore/pull/115): **Visibility Toggle**: toggled for all fingering-text
+ [Modified Command](/worldwideweary/MuseScore/pull/115): **Beam style**: shortcuts can affect fingering placement as LH-Guitar style vs normal   
+ [New Behavior](/worldwideweary/MuseScore/pull/170): **Fingering Text Entry**: CTRL+M ("Hardwired" for now) will toggle/untoggle LH-Guitar fingering for convenience  
+ [New Behavior](/worldwideweary/MuseScore/pull/170): **Fingering Text Entry**: Because of automatic moving forward, I've limited the "jump to next note" to only be up to the next system ahead, just in case there's a large gap between current note entry position and some extra section later in the score.  
+ [Enhancement](/worldwideweary/MuseScore/pull/170): **Fingering**: Strange/peculiar offsetting with non-beamed notes no longer occurs  
+ [Enhancement](/worldwideweary/MuseScore/pull/170): **Fingering**: Consider arpeggios during layout.  








### Miscellaneous Fixes

+ [Fix](/worldwideweary/MuseScore/issues/184): **Reset:** Leading space is now included in the reset action      
+ [Fix](/worldwideweary/MuseScore/issues/181): **Beam Drawing:** Finally got rid of odd-ball jagged compaction of beams in certain scenarios     
+ [Fix](/worldwideweary/MuseScore/issues/9): **Inspector: Textline** inspector no longer clears itself when clicking into the text edit fields for **begin/continue/end**   
+ [Fix](/worldwideweary/MuseScore/pull/105): **Layout - Arpeggios**: When cross-staffing via Ctrl+Down, keep appropriate layout  
+ [Fix](/worldwideweary/MuseScore/pull/101): **Status Bar: Show characters**: More glyphs show normally when reading from text-base  
+ [Fix](/worldwideweary/MuseScore/pull/79): **Piano Roll Editor**: Make "Change Playback Length" default view (like in 3.6.2)  
+ [Fix](/worldwideweary/MuseScore/pull/54): **Note Entry**: Tying while in voice 2-4 could skip to next chord/rest, wherever that may be, instead of moving to the next logical input position.  
+ [Fix](/worldwideweary/MuseScore/issues/23): **Command**: Diatonic pitch up/down (Keep degree alterations) absolutely keeps accidentals, regardless of key-signature  
+ [Fix](/worldwideweary/MuseScore/pull/94): **Playback**: Seeking due to move-functions is more stable (No visual jitter)  
+ [Fix](/worldwideweary/MuseScore/pull/94): **Playback**: Highlighted notes no longer occasionally linger/hang when user navigates during playback  
+ [Fix](/worldwideweary/MuseScore/pull/154): **Layout**: Repeat dots on some fonts were situated incorrectly  
+ [Crash Fix](/worldwideweary/MuseScore/pull/53): Slur crash when dragging a segment on a different system after first selecting the previous segment (didn't seem to happen in 3.6.2 but in 3.x later)
+ [Fix](/worldwideweary/MuseScore/pull/161): **Ctrl-Click (Z-Order)**: Text element overlapping another text element can more easily be selected without accidentally entering edit-mode.  
+ [Updates 1](/worldwideweary/MuseScore/pull/170) [Updates 2](/worldwideweary/MuseScore/pull/171): **Too lazy to enumerate them here**: Various fixes and changes (maybe later)  





### File Save

+ [File Save](/worldwideweary/MuseScore/pull/112): **Save As**: applies a new timestamp for creation date instead of keeping the original  
+ [File Save](/worldwideweary/MuseScore/pull/81): **Save As**: If suffix non-existent during save dialog, default to compressed .MSCZ format instead of error message  
+ [File Save](/worldwideweary/MuseScore/pull/112): **Save**: includes new date tag for _last saved_ separate from creation date  
+ [New Command](/worldwideweary/MuseScore/pull/135): **Export MIDI (automatically)**: separate files for each part, with no dialogues  
+ [New Command](/worldwideweary/MuseScore/pull/176): **File > Close All**: Close all opened scores  
+ [New File Menu](/worldwideweary/MuseScore/pull/176): **Save/Load Currently Opened Scores As Archived**: Similar to "Recent Score" list, but distinct with slightly more control of being able to manually store and reload them all at once. 
+ [New File Menu](/worldwideweary/MuseScore/pull/214): **Archive Scores**: Now allow for multiple sets  
+ [Export Dialogue](/worldwideweary/MuseScore/pull/204): **PDF Export Directory**: can be defined as distinct from the current working directory of an opened score           



## Speed Up

+ [Enhancement](/worldwideweary/MuseScore/pull/170): **Layout Efficiency**: Cycle of hairpin style is faster now (noticed the slowdown at 100 pages in)  
+ [Enhancement](/worldwideweary/MuseScore/pull/170): **Layout Efficiency**: Placements of LayoutBreak
+ [Enhancement](/worldwideweary/MuseScore/pull/170): **Layout Efficiency**: Placements of Text Line / Pedals
+ [Enhancement](/worldwideweary/MuseScore/pull/170): **Layout Efficiency**: Fixed slowdown of selection of edit-element (slur) when first loading a large score
+ [Enhancement](/worldwideweary/MuseScore/pull/170): **Layout Efficiency**: setProperty() for slurs would perform unnecessary layouts
+ [Enhancement](/worldwideweary/MuseScore/pull/170): **Layout Efficiency**: Insert/Remove/Split/Join measures is faster now
+ [Enhancement](/worldwideweary/MuseScore/pull/170): **Layout Efficiency**: Insert TimeSig/KeySig/Clef should be faster now in larger scores
+ [Enhancement](/worldwideweary/MuseScore/pull/170): **Layout Efficiency**: Removed a full-score layout when saving because of wait-time on a large (100+ paged) score. Slow-down was caused by a pre-layout of score prior to forming a thumbnail image for MSCZ file
+ [Enhancement](/worldwideweary/MuseScore/pull/170): **Layout Efficiency**: Note-Entry activation immediately after loading score without performing another action first caused an unnecessary full score layout. Slow for large scores.
+ [Enhancement](/worldwideweary/MuseScore/pull/170): **Layout Efficiency**: Fix slur locking up after copy/paste of certain situations (nodes wouldn't move).  


