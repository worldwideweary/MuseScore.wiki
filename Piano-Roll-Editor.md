
***
Piano Roll Editor (PRE) Upgrade
***

- Activate with new toolbar icon (and command shortcut: `toggle-piano-roll`) 
  
  <img width="43" height="43" alt="image" src="https://github.com/user-attachments/assets/39cdbe2b-9f97-491e-bf25-5dcaa4097b1e" />  
  
- **Dockable**: Keep it open and have it update its view in relation to ScoreView
  - Dimensions will retain through instances of the application

**Dockable widget**:

<img alt="image" src="https://github.com/user-attachments/assets/5e74799a-3852-49c4-8a31-d25a1d2e612d" />


**[ 1 ] Editable Staff**
- The user can have **entire score**, **part**, or a peculiar **staff** in view, so there has to be a defined "editing" staff. The editing staff gets updated automatically when a single note is selected, but it can also be manually chosen in the drop-down list. This is what dictates which staff a new note gets applied to in draw mode.


**[ 2 ] Vertical Orientation** mode with a "falling" note view with horizontal keyboard
  - <img alt="image" src="https://github.com/user-attachments/assets/19e950f0-5315-4dc7-8ce9-a2ed907da658" />
  - **Keyboard-aligned grid** option (vertical only) to attempt to bind the grid to the keyboard's sizing since there's a sort of "imbalance" of the keyboard in relation to perfectly separated grid lines
  - Editing abilities still exist in Vertical Orientation (it isn't for viewing only)
  - The Levels Editor also got a Vertical update to show vertically, though I find it rather odd and would stick with Horizontal for editing.
  - Horizontal view can also show playback cursor at the threshold where the keyboard is, acting like Vertical mode slightly with this option enabled:
    - `ui/pianoroll/playback/followAtKeyboard`

  

**[ 3 ] Display Scope**: not just limited to one-staff view anymore. View can include **entire part** or **entire score**
  - If opened without a score selection, default Scope will be the entire Score with first staff as editing staff
  - **Part view** is default for a staff, so a grand piano for instance will show both staves at once
  - If user wants to limit view to only one staff, that's possible by switching to Staff scope

**[ 4 ] Levels Editor Toggle**
  - Instead of needing to drag it down out of sight, there's a toggle to hide/show
  - To reiterate, this thing down below:
    - <img width="827" height="371" alt="image" src="https://github.com/user-attachments/assets/3c0cf81e-1409-448f-aaac-b72ada7c4c17" />
  - It reacts with more 'live' updates related to note editing. In fact, the entire Piano Roll Editor is more 'live' feeling now

**[ 5 ] Coloring Scheme**
- **Voicing**: (uses standard Voice 1-4 coloring editable in Advanced Preferences)
- **Staff**:  Per-staff coloring (up to 4 staves of instrument can be distinguished in Advanced Preferences
  - `ui/pianoroll/note/unselected/color/[staff1-staff4]`
- **Instrument**: per instrument coloring based on Mixer color
- For some reason, the 2024 update in 3.7-Evolution hard-coded the coloring scheme to be non-definable four-voicings that were not in accord with the actual Advanced Preference voicing colors. Also, it forced a purple color when attempting to show actual Note Events. That's no longer the case with these options here. User has control.

**Coloring**
- **Selection color** is customizable in Advanced Preferences
  - `ui/pianoroll/[dark/light]/note/selected/color`
- **Border color** of notes is customizable to be either lighter or a darker version of whatever the note color is in Advanced Preferences
  - `ui/pianoroll/coloring/noteBorder/lighter`
- Reminder: **Dragging color** color is definable in Advanced Preferences
  - `ui/pianoroll/[dark/light]/note/drag/color`
- **[7]** Toggle to **honor the custom coloring of noteheads** in the PRE
- Right-click menu allows to **set/reset custom notehead color directly within PRE**



**[ 6 ] Auto/Duration/Onset note style** 
- Onset: **Diamonds**
- Auto: Drumsets get Diamonds by default, Duration for others. User can dictate this for the instrument though. 
<img width="232" height="369" alt="image" src="https://github.com/user-attachments/assets/a05a83df-3727-47cf-9590-76ffddc24bec" />

**[ 7 ] Honor user color**
- Override the coloring scheme if a notehead has a customized color

**[ 8 ] Show pitch names**
- Toggle to show/hide the Tonal pitch class + Octave
- This was updated to make the text be relativistic so that it can be larger if zoomed in:
  - <img width="270" height="243" alt="image" src="https://github.com/user-attachments/assets/051a2b17-d1ef-4433-95b1-32640b7a741f" />


**[ 9 ] Regroup Voicing** (Action)
- This attempts to reconfigure voice 1-4 based on high-to-low qualities. Experimental, but useful now that there's Auto-Voice which doesn't do the standard tying behavior: it rather chooses a new voice for note entry if need be. 

**[ 10 ] Piano Roll Control toggle** This allows for making the top three toolbars invisible, particularly useful if the user wants the PRE for viewing purposes only:
- <img width="645" height="492" alt="image" src="https://github.com/user-attachments/assets/36ac3817-db5a-47c5-bfe9-20a428adc2e1" />
- Update: The whole PRE can collapse down to the size of the keyboard, so it can function quite literally as an OnScreen Keyboard replacement.


**[ 11 ] Pitch Control**
- This was originally just a read-out of selected pitch. It's been updated to allow entry. That's right, so there's now an ability to set an arbitrary number of notes of whatever pitch to become a particular pitch. Might be useful... 

**[ 12 ] Auto Voice**
- Instead of utilizing ties by default, make use of the available 4 voices per staff. 
- For example, this was performed merely by click-dragging (click-dragging updates the entry duration), 
then regular clicks without having to change voices or anything else:
  - <img width="1023" height="213" alt="image" src="https://github.com/user-attachments/assets/369f12e6-6225-4211-8dfc-fdf3ff10f8cc" />
- Still resorts to tying if the voicings are exhausted and nothing is compatible with an attempted note insert
***
_Some of the following information may be redundant statements regarding the above_
***


**Keyboard**:
- **Playback highlighting** following color-scheme + note coloring if advanced preference enabled
  - `ui/pianoroll/playback/highlight/keyboard`
- **Show selected notes** during editing on the keyboard also if advanced preference enabled
  - `ui/pianoroll/selection/highlight/keyboard`
  - <img alt="verticalscroll" src="https://github.com/user-attachments/assets/0439df48-8cdc-4b6b-869a-d95c6e3cabe7" />
- The PRE is dockable also to the side, and additionally collapsible to the keyboard.
  - For instance, it could be used as a Drum entry with collapsed view:
  - <img alt="image" src="https://github.com/user-attachments/assets/64a79cc8-e05e-4979-99c2-a8b6149e49bf" />
- Allows to expand the key length by 225% with Alt+Scrollwheel, or down to 75%. Its length will be retained across applications
- Also can expand the key width
  - <img width="501" height="103" alt="image" src="https://github.com/user-attachments/assets/4757e77d-3c43-40a3-9d0b-0803f6db3b28" />
  - <img alt="image" src="https://github.com/user-attachments/assets/e5631ab5-9822-4ba1-874c-cf14094d3697" />
  - In other words:
  - <img width="384" height="586" alt="resizeKeys" src="https://github.com/user-attachments/assets/7572abaf-8c64-49d4-8a78-0f35f5a1b80a" />

- Note Entry is allowed, just like the OnScreen Keyboard. 
- Should show user input from MIDI just like OnScreen Keyboard. 
- Glissando style preview is allowed: swipe across works unlike the OSK which sticks to one key only
- Velocity preview when clicking: area towards bottom-edge is loudest, top-edge being quietest. When performing Note-Entry, however, the default (e.g. absolute 80) is utilized.
 



**Playback Updates**: 
- User can **select a timeline position - playback cursor will jump there**. Before, the user could only select a note when not playing back to change the cursor.
- **Rewind will now immediately update the cursor** to the beginning of the score and update the view.
- Disable editing while playing back
- **Loop start/end can be set** via Ctrl+Click (start) and Shift+Click (end). 
- Loop start/end can be set by making a selection of notes, and then enabling loop-on afterwards
- Loop flags were pointing outward originally, so fixed that to retain the same correct ScoreView look
- Recentering should only happen after 'beyond' a certain point. If starting early, don't jag the view like it did. Much easier on the eyes
- Advanced preference to allow hiding the vertical red line for playback cursor
  - `ui/pianoroll/playback/cursor/show`
  - This is especially useful since it can get in the way of seeing the tie-lines since it gets updated when you click in the grid. 
  - Plus, the triangular head will still manifest in the timeline, so there's still a visual as to where the playhead is located
- **Highlight currently playing notes**
  - Toggleable via Advanced Preference:
    - `ui/pianoroll/playback/highlight/notes`








**Selecting**:
- **Selecting a note automatically switches the editing staff**, so add-note will then use that for where to place a new note
- Immediately selects, instead of waiting for mouse-release button
- Add Note Tool: **Shift+Click selects a note**.
- Add Note Tool: **Shift+Drag does lasso selection**, the result will NOT update the editing staff like regular single selection.
- **Highlighting of selected note gets higher z-order**, making sure another note that overlaps that time-domain doesn't draw above it

  
**Editing**:
  - Now attempts to ensure pitch range visibility of notes when first activated. Original PRE could be totally off at times

  - There are now three toolbar rows instead of two to conserve horizontal space. These can all be hidden by way of a chevron button which resides by the Keyboard **[10]** itself (on top in horizontal, to the left in vertical view)

- Icons in toolbars now follow the MuseScore icon width/height in Preferences

- Pianoroll View updates automatically when switching scores
- Upgrade: previously, if destination voice didn't exist, switching to another voice failed
- Upgrade: expand voice 2-4 rests if need be to allow adding notes where previously it failed
- Upgrade: keeps active selection after performing a bulk-note (list-selection) drag 
- Upgrade: dragging a note now retains its original staff like up/down keys. For some reason that wasn't previously correct
- Upgrade: Time/Measure position shows on "Cursor" label, where previously only the pitch showed
- Upgrade: Zoom used to lose track of mouse position, but is corrected now 
- Upgrade: Make sure to update ScoreView and adjustCanvasPosition for all activities having to do with selection (e.g, going to higher/lower pitch in chord failed to update), or editing positioning/pitch of a note. If the selection is a multi-selection, view defaults to the first item in that selection.
  - For example, holding down the right-arrow:
  - <img width="775" height="356" alt="scoreFollows" src="https://github.com/user-attachments/assets/ed0eef3c-cb37-4244-b486-10845093e2ec" />
  - Stuff like this just didn't happen in the original PRE. You couldn't select the next note by pressing left/right. And if you did select a note in the PRE with the mouse, the score view would not update. 
- Little fix: when dragging note edges, the mouse cursor would change when passing through the original edge position, which was confusing and rather useless. 
- Upgrade: **Dotting toolbars did absolutely nothing for some reason**: they now affect input duration
- Upgrade: **After placing a drag-lengthed note, the durations + augmentation dots will manifest the resulting duration** if the result will fit within that scheme, otherwise nothing will be toggled
- Reminder: **Whatever the last custom drag-length was, that now is the new input length**
- Editable staff (originating staff from right-click menu in ScoreView) automatically switches if user single-clicks a note. Its staff takes priority
- User can select the editable staff manually in a drop-down menu also
- AUTOMATIC VOICE EDITING: note entry can now utilize various voices automatically instead of relying on tie-group behavior.
	- This is aided by the "Regroup Voicing" button, which attempts to do Voice 1-2-3-4 ordering. It's not great but better than nothing
	- "Regroup Voicing" is potentially a regular ScoreView function
- **Velocity offset box shows +/- more explicitly** to reaffirm its offsetness rather than what it used to show: percentage
- Fixed: Velocity used to perform a slight miscalculation when switching between relative and absolute back and forth
- Fixed: Multiple note selection can switch velocity type from offset/absolute in the PRE. Before, it early returned erroneously








**Add Note Tool** (Pencil):
- **For drumset: honor drum's voice-mapping when [automatic voicing] is enabled**
- **Shift+Drag allows for lasso selection**
- **Control modifier switches to the Erase tool when held down**. Dragging works for this too
- **Shift+Click can be used to clear selection** if applied to an empty grid instead of needing to switch to selection mode to do so
- Stronger attempt to keep all forward/backward ties when adding notes at same time position with various lengths
- 3.x had resulting lengths of input dictated by rest sizes on the score. This no longer occurs, but still utilizes chord-lengths to allow for appropriate tying 
- Fixed: whole-note was default toggle-state even though actual input state was quarter note
- Diamond onset notes will apply to grid positions while dragging. The user can "pull back" and also erase the notes that were placed in this process in one action. 
- Single clicking with diamond notes applies to the the grid position, so it will appear at the previous grid line when clicking in a grid area.



**Change Playback Length Tool**:
- **Removed the 3.7-Evolution "everything is purple"** and instead now honor the color scheme selection still
- **Lasso Selection will occur with the standard click+drag** instead of doing nothing
- **Undo/Redo includes the entire selection change, not individual ones** if performed on multi-selection
- Stop updating preview when dragging an edge behind what is possible (for tied notes)
- Fix: **show full range of tie-chain instead of merely the first note** when extending right-edge of note


**Cut tool**:
- Cutting in 3.x resulted in a tied note, unlike 3.6.2. **I reverted this to allow for truly cutting a note**, all the while making sure to retain that ability in calculations to help form appropriate ties when placing notes on the PRE as with the updates in 2024
- Cutting will attempt to honor existing ties, however. For instance, two whole-notes tied together, when cut at the first quarter position, will result in a quarter note followed by: a quarter note tied to a half note tied to a whole note. 
- **Shift modifier switches to apply/remove ties** without need of switching to [tie tool]
- **Rhythm Rebuild: Control+Click consolidates a tied chain into a single note within a measure**, or something similar akin to "Regroup rhythms" on a single note 
  - There is no toggle/mode for this, but only a shortcut. Maybe could consider doing something to aid discoverability, but for now, activating **Ctrl will update the mouse cursor icon** to show a + sign on a tie.
- **Also can "drag" through notes and cut through gridlines**, for example converting a whole note into consecutive 8th notes with one drag action.
- Here's an example of CUT + TIE + Consolidate (nifty):
    - <img width="275" height="207" alt="videoCutTieConsolidateSmall" src="https://github.com/user-attachments/assets/d59cbb38-ebe2-40ab-8e71-75bc9aef4b9c" />

- Tuplets grid previously disabled cutting but didn't inform the user visually, so disable the cut toggle button when tuplets > 1 
- The Scissors cut "behind" the grid when clicking (as with placing a note "in" the grid" where it starts at the previous grid line), yet they drag "through" the grid bars, which feels "forward". The click-behind takes some getting used to, but easy nonetheless
- Cut tool is disabled when using onset (diamond) view








**Tie tool**:
- I prefer using Shift+Click/Drag with the Cut Tool since it's multiple purpose, but this has the benefit of not needing any modifier
- Ties apply/remove in a forward motion as with ScoreView's adding a tie
- Tie tool is disabled when using onset (diamond) view
	



Moving notes:
- Continue showing pitch names while dragging
- Make original position look more transparent instead of same selection color
  - <img width="275" height="266" alt="shadowMove" src="https://github.com/user-attachments/assets/9ac7a605-9fb5-4bec-882f-b57cc3150ddd" />
- Should now feel a little more "literal" when moving between grid positions
- Dragging note's start/end 
  - This will start automatically extending once into the grid, as opposed to the asymetric "overspill" backwards but "wait til next grid" for forwards as with 3.6.2


**Levels Editor** (the thing below with draggable points) 
- Visibility toggle to show/hide (saves room when not in use). This is remembered across MuseScore sessions
- Live update during dragging also (preview data)
- Shows corresponding note via temporary highlight when changing data:
- Velocity (relative) is now the default option view, since it's more relevant
- Lerping (drag-through) can apply to non-selection, so long as no selection exists, otherwise it applies only to that which is selected
- Wider bars that are more easily grabbed for each node, but with that is the tradeoff that it's more difficult to begin
	  "drag-sweep editing", so:
- CTRL modifier will enable drag lerping, disabling any individual grabbing of nodes. Once lerping occurs, CTRL modifier is no longer required to continue lerping

- CTRL Click will consolidate multiple notes' data at the same time duration. 
  - Demonstration + temporary highlight:
  - <img width="320" height="740" alt="temporaryHighlightAndCtrlSinglePoint" src="https://github.com/user-attachments/assets/fafc08df-8128-4cbe-80cd-9784c9d99397" />

- Shift Click will allow lerping multiple notes to take the same data starting with the first change. Maybe that sounds confusing, but it isn't:
  - <img width="500" height="740" alt="shiftLerp" src="https://github.com/user-attachments/assets/97d8ad7c-a785-4f1f-8e0f-25cb7260a829" />


- Coloring scheme and note color is reflected in the Levels Editor
- Numerical labels are slightly larger (from 7pt to 9pt)
- Relative pitch reads +/- 128 not 200 
- Undo/Redo isn't per small gesture but the entire change/dragging change
- Spinbox values "live"-update now during length/onset operations
- Durations changes are for Note Events, not score event positions, so disable the spinbox when not in appropriate mode, otherwise not seeing any changes in the wrong mode can be confusing.
- Drag color (in advanced preferences) is used to differentiate notes when not selected but affected by Piano Level changes. Personally I just keep that equivalent to the selection color 
 
**Zoom**:
- Allow for further zooming in than before


**UI/Editable Spin Boxes**:
- Pitch box now updates automatically after a drag/repitch change
- Pitch box now is writable and can dictate what the note(s) are pitch-wise
  - User can type in things like Fb5 A#2, or use the spin box
  - Attention: useful function for special reasons: something you'd expect in a plugin or something
  - Direction sensitive: up for sharp, down for flat
  - Multi selection: don't manifest pitch if selection not uniform pitchwise
- **SpinBoxes now can take up/down arrows to move the values**. Before, they had no keyboard focus
  - <img width="275" height="133" alt="spinboxes" src="https://github.com/user-attachments/assets/6c76e4bd-e696-41ab-b5d0-b71ee8325d5b" />






Note Style:
- Length: normal rectangular
- Onset (Diamond): For drum-style non-length representation
	Even though they have actual length, they manifest only at grid points and therefore can't be
	Length extended normally, but they can be moved around via dragging (offsets or move operation).
	- Make sure to consider a click within the grid to be selecting nothing instead 
	  of hitting the note as with a rectangle note, even though in essence the notes are the same
 	- Erase tool makes sure to get actual diamond shape instead of grid position for hit-point
	  Length (Rectangle): as usual 
	- Note dragging during [add note] as diamonds will apply as "blitting" out notes at grid points instead of extending a length
- This option is stored as an attribute to the instrument so that it is preserved rather than a temporary view state
- There's an "Auto" version which will choose this diamond type for drumsets automatically, but it can be overriden as "Length" (rectangles)


**Other Fixes**:
- Timeline, Drumset Entry, and also Text Edit tools will automatically be placed vertically stacked with the pianoroll editor. Most things default to be horizontally laid out from what I could tell. I think Score Comparison Tool still stacks horizontally with it, but I'd advise against using that in conjunction with the PRE.

- A really large score can be very very choppy when playing back in 3.6.2 or even the updated 3.7-Evolution. Efficiency updates have improved this tremendously, so like a 400 page score is fairly decent on playback. I would've like to have had achieved some "game like" smoothness but still haven't figured that out, but so far it's much better than it was. 

- Placing a note within the domaion of MMRests would cause crashes in 3.6.2, and weird behavior in 3.7-Evolution. This should work just fine now with Add note and Paint note modes.  


…_probably forgot something_… 


And in no way is this an endorsement for smoking: There's a "paint" tool that allows for drawing more freely during drag-state: 
<img width="390" height="324" alt="image" src="https://github.com/user-attachments/assets/25c268cc-ccda-4f56-b78a-710494233a34" />


P.S.
`ui/piano/userInputColor`
- Defines color of note input from MIDI and when clicking the Keyboard



Hopefully it's useful. Long live the MuseScore 3.x series until they get something going better for the newer versions.