My attempt at being thorough through MuseScore observations. 

# Historical personal pull requests from 3.6.2 and before:

### 1. First Issue - Fix #269404: The ending text of a text line now incorporates the user defined vertical placement.  
**2017.01.05** - Inquiry: https://musescore.org/en/node/154106  
**2018.02.13** - Issue: https://musescore.org/en/node/269404  
**2018.04.04** - **Pull Request**: https://github.com/musescore/MuseScore/pull/3603, https://musescore.org/en/node/271041  
Observation: Reiterates my mindset at the time: The suggestion stayed as a mere suggestion for over a year, and then I finally figured I'd need to do it myself and attempted a source-code change in order to be able to go from:  
![image](https://github.com/user-attachments/assets/9e46b11e-328c-43aa-808c-097fba4935f2)  
to this (amongst other things):
![image](https://github.com/user-attachments/assets/c8d5af14-0610-467f-ad53-7bebb694ee05)  

or this 
![image](https://github.com/user-attachments/assets/1725a1fc-41b1-44ce-ae9a-c941e8b1f32b)
rather than: 
![image](https://github.com/user-attachments/assets/1e518222-90b3-42ea-a409-11063bebf13a)

***

### 2. [Command] Next/Previous System shortcut
* 2020.01.09 - https://github.com/musescore/MuseScore/pull/5596
* 2019.08.25 - **PR**: https://musescore.org/en/node/293732  
Wasn't merged, but would become part of another PR


### 3. Highlight Palette-Search text upon issuing keyboard shortcut command
* 2020.02.02 - https://musescore.org/en/node/300485
* 2020.02.04 - https://musescore.org/en/node/300596
* 2020.02.04 - **PR**: https://github.com/musescore/MuseScore/pull/5670

### 4. Similar Beat Filter
* 2019.10.04 - Issue: https://musescore.org/en/node/295235
* 2020.01.24 - **PR**: https://github.com/musescore/MuseScore/pull/5637
* 2020.06.06 - Manually merged into 3.x
* 2020.09.09 - Issue: https://musescore.org/en/node/310223 (Shortened measures problem)
* 2020.09.09 - Fix: https://github.com/musescore/MuseScore/pull/6547
* 2020.11.23 - Merged into 3.x

### 5. Diatonic transpose shortcuts (keep degree alterations) 
* 2020.01.02 - https://musescore.org/en/node/299191
* 2020.01.02 - **PR**: https://github.com/musescore/MuseScore/pull/5577
* 2020.06.06 - Manually merged into 3.x
* 2020.09.12 - Update: https://musescore.org/en/node/310373 (Play sound and update OnScreen Keyboard)
* **PR** https://github.com/musescore/MuseScore/pull/6553
Observation: This needed some efficiency gains later applied in [personal]

### 6. Page-Width shortcut (toggles between that and previous zoom level)
* 2019.10.04 - https://musescore.org/en/node/295257
* 2019.12.28 - **PR**: https://github.com/musescore/MuseScore/pull/5564
* 2020.06.06 - Manually merged into 3.x

### 7. More Default Zoom Preferences
* 2015.07.10 - Issue(s): https://musescore.org/en/node/68431
* 2020.01.20 - **PR**: https://github.com/musescore/MuseScore/pull/5623
* 2020.06.06 - Manually merged into 3.x

### 8. Go to first empty trailing measure / Go to top staff / Go to previous or next system
* 2020.01.18 - https://musescore.org/en/node/299829
* **PR**: https://github.com/musescore/MuseScore/pull/5620
* 2020.06.06 - Manually merged into 3.x
* 2020.06.17 - Update (Fix potential crash): https://github.com/musescore/MuseScore/pull/6223
* 2020.08.12 - Update (Handle Multimeasure rests) https://github.com/musescore/MuseScore/pull/6444

### Aside fix: Vertical frame drag bug
* 2020.06.29 - https://github.com/musescore/MuseScore/pull/6308

### Aside fix: Fix palette search shortcut functionality
* 2020.11.02 - https://github.com/musescore/MuseScore/pull/6802

### 9. Gonville's system bracket offset
* 2020.08.13 - **PR**: https://github.com/musescore/MuseScore/pull/6445
* 2020.09.02 - Manually merged

### 10. Get Transpose up/down commands to work on a range instead of score-wide
* 2019.09.29 - https://musescore.org/en/node/295020
* 2019.12.30 - **PR**: https://github.com/musescore/MuseScore/pull/5568
* 2020.06.06 - Manually merged into 3.x
* 2020.11.23 - Merged into master branch

### 11. Update "pure" line bracket to not extend vertically beyond staff/system
* 2020.11.23 - **PR** - https://github.com/musescore/MuseScore/pull/6907
* 2020.11.23 - https://musescore.org/en/node/313433 

### 12. Navigation Commands: Next/Prev Frame, Next/Prev Section, Go to recent playback cursor position
* 2020.11.14 - **PR**: https://github.com/musescore/MuseScore/pull/6858

### 13. Glissandos collide with double-digit start fretmarks
* 2020.10.16 - **PR**: https://github.com/musescore/MuseScore/pull/6680
* 2020.11.30 - Merged

### 14. Provide extra non-toggled post-application versions of accidental commands
* 2020.11.24 - **PR**: https://github.com/musescore/MuseScore/pull/6921
* 2020.11.24 - Merged
* 2019.11.21 - Request: https://musescore.org/en/node/297458

### 15. Let fretboard diagrams include open strings with multiple dots
* 2020.12.03 - **PR**: https://github.com/musescore/MuseScore/pull/7004
* 2020.12.08 - Merged
* 2020.09.28 - Issue: https://musescore.org/en/node/311039


### 16. Correct focus-in problem when a dialog box is open
* 2020.12.03 - **PR**: https://github.com/musescore/MuseScore/pull/7005


***
About this time domain here is when 3.6.2 was clamped down/feature freezed
*** 

### 17. Fretboard Diagrams - Several strings are shown incorrectly as unplayed
* 2021.01.28 - https://musescore.org/en/node/316504
* 2021.02.29 - **PR** - https://github.com/musescore/MuseScore/pull/7455
* Unmerged into 3.6.x
***

### 18. Give playback cursor a distinct color preference
* 2021.02.10 - **PR**: https://github.com/musescore/MuseScore/pull/7458
* 2018.08.21 - Issue: https://musescore.org/en/node/275483
* Unmerged into 3.6.x
* 2021.03.09 - Merged into 3.x

### 19. Onscreen Keyboard now showing actual note events (Trills/Tremolos/Etc)
* 2021.02.12 - **PR**: https://github.com/musescore/MuseScore/pull/7481
* 2020.12.06 - https://musescore.org/en/node/314060
* Unmerged into 3.6.x

### 20. SVG honors z-order of staff-lines and includes Staff Type Changes
2021.02.06 - https://musescore.org/en/node/317084
2021.02.07 - **PR**: https://github.com/musescore/MuseScore/pull/7443
Status: Unmerged into 3.x, but brought into "PR #9000" which became "MuseScore Evolution", along with the above unmerged PRs

End of "3.x"

## MuseScore4 Aside:
2023.03.20 - Page Background Wallpaper is reset when restarting the program
* https://github.com/musescore/MuseScore/issues/16930
2023.10.08 - Zero overscroll when canvas' [limit scroll area to page borders] enabled
* https://github.com/musescore/MuseScore/issues/18618

## "3.7" Pull Requests:

2023.08.13 - Plugin Creator: Automatically reload .qml file when executing + provide save/load shortcuts
* https://github.com/Jojo-Schmitz/MuseScore/pull/155
* https://github.com/Jojo-Schmitz/MuseScore/pull/156

2024.02.16 - [Enhancement] [Advanced Preference] Disable mouse-based note entry, and instead select notes/rests while retaining Note Entry mode]
* https://musescore.org/en/node/122096
* https://musescore.org/en/comment/1229334
* **PR**: https://github.com/Jojo-Schmitz/MuseScore/pull/323
* Shortcut + Icon provided: https://github.com/Jojo-Schmitz/MuseScore/pull/330

2024.02.28 - Section break not properly laying out measure numbers
* https://github.com/Jojo-Schmitz/MuseScore/pull/346

2024.02.29 - Time/Date Mixup for footers
* https://github.com/Jojo-Schmitz/MuseScore/pull/354

2024.03.04 - Crash on Voice 2-4 expanding into new measure
* https://github.com/Jojo-Schmitz/MuseScore/pull/364

2024.03.11 - [Interaction] Fix: Playback keeps constraint of borders like while navigating
* https://github.com/Jojo-Schmitz/MuseScore/pull/377
* 2024.05.06 - https://github.com/Jojo-Schmitz/MuseScore/pull/467 (Rewinding in horizontal mode)

2024.04.06 - [Tab Layout] Allow fingering string text to affect which tablature string is attempted to apply on a linked staff/tab staff
* https://github.com/Jojo-Schmitz/MuseScore/pull/403
* Closed as not deemed as desirable by guitarists

2024.04.15 - [Emmentaler Font] Fix headless PDF output of treble clef (Shown in eVince etc)
* https://github.com/Jojo-Schmitz/MuseScore/pull/417

2024.04.16 - [Fix] Pasting repeat barline (probably other things also potentially) 
* https://github.com/Jojo-Schmitz/MuseScore/pull/421

2024.04.16 - [Enhancement] [Toggle Command] Enable/Disable playback while editing
* https://github.com/Jojo-Schmitz/MuseScore/pull/423

2024.04.27 - [Enhancement] Note Entry for Mouse Enable/Disable: Save toggle state so icon is correct upon new session
* https://github.com/Jojo-Schmitz/MuseScore/pull/450

2024.04.30 - MSCZ Mu4 Compatibility Style Fix
* https://github.com/Jojo-Schmitz/MuseScore/pull/453

2024.05.01 - Include text alignment in line layout (Updated)
* https://github.com/Jojo-Schmitz/MuseScore/pull/455

2024.05.04 - Remove newlines in status bar (Esp. found in multi-lined fingering texts)
* https://github.com/Jojo-Schmitz/MuseScore/pull/463

2024.05.12 - Fix #472 - Crash copying tuple cross-staff
* https://github.com/Jojo-Schmitz/MuseScore/pull/473

2024.05.31 - Fix background export on combined PDF
* https://github.com/Jojo-Schmitz/MuseScore/pull/495

2024.06.05 - Fix reset of harmony texts during edit/move
* https://github.com/Jojo-Schmitz/MuseScore/pull/496

2024.07.27 - Update mscoreTab.ttf to include a 64th headless french tab symbol (Haha, wtf)
* https://github.com/Jojo-Schmitz/MuseScore/pull/548

2024.08.10 - Fix #556: Measure Number offset not updating all systems
* https://github.com/Jojo-Schmitz/MuseScore/pull/566

2024.08.11 - Import XML - Verify segment to prevent potential crash
* https://github.com/Jojo-Schmitz/MuseScore/pull/570
* https://github.com/Jojo-Schmitz/MuseScore/pull/571

2024.08.28 - Enhancement: Remember and restore master volume state between instances of Musescore
* https://github.com/Jojo-Schmitz/MuseScore/pull/597

2024.08.29 - Enhancement: [Command] Voice cycling within range-selection without need of selection filter
* https://github.com/Jojo-Schmitz/MuseScore/pull/599

2024.08.31 - [Note Entry] Allow [move to previous chord] to use note-entry voice when score selection is of a different voice
* https://github.com/Jojo-Schmitz/MuseScore/pull/605

2024.09.01 - [CMD: up/down chord] Traverse as list after range selection (Functions as a chord level selector)
* https://github.com/Jojo-Schmitz/MuseScore/pull/607

2024.09.02 - [Cmd: Double/Half Duration] Allow to apply to a list selection - equivalent to pressing a duration toggle. Shift also allowed
* https://github.com/Jojo-Schmitz/MuseScore/pull/609

2024.09.04 - [Cmd: insert/append measure] dialog should have spinbox highlighted by default ready for keyboard entry 
* https://github.com/Jojo-Schmitz/MuseScore/pull/615

2024.09.12 - Fix: [HBox] undo stack for editDrag
* https://github.com/Jojo-Schmitz/MuseScore/pull/635

2024.09.12 - Fix #414: Crash when re-applying time signature to parts (out of bounds)
* https://github.com/Jojo-Schmitz/MuseScore/pull/637

2024.09.17 - [Fix] External font loading problem with text cursor accessing unaccessible textbase
* https://github.com/Jojo-Schmitz/MuseScore/pull/646

*** 



# Conversation/Chronology/Issues 
## 2024

2024.09.07 - Make Lasso Selection default behavior (instead of hand/drag tool)? [_Merged into personal_]
* https://musescore.org/en/node/368298

2024.04.10 - Only play sound during playback, and not editing [_Merged into "3.7"_]
* https://musescore.org/en/node/362738

2024.03.18 - Showing naturalization of key signature when using C major (next system)
* https://musescore.org/en/node/361938

2024.02.15 - Keep mouse as pointing device when entering notes from computer keyboard [_Merged into "3.7"_]
* https://musescore.org/en/node/360642

2024.01.24 - Layout question:  Is it possible to set page margins per section?
* https://musescore.org/en/node/359639
* "Hackable margins per section"

## 2023
2022.04.10 - Fretboard plugin updated to include auto-forward / replacement 
* https://musescore.org/en/node/295404#comment-1185554

## 2022

2022.10.22 - Text Lines: centered text automatically (and with angle) [_Fixed in personal_]
* https://musescore.org/en/node/335702

2022.09.26 - Image Capturing measures/systems easily (and bulk export!)
* https://musescore.org/en/node/335395

2022.09.02 - Note Entry: Tying while in non-voice-1 may skip empty measures to an existing ChordRest
* https://musescore.org/en/node/334826


2022.01.29 - Voice cycling in range [Personal]
* https://musescore.org/en/node/328882

2022.01.25 - Chord Level Selector Plugin
* https://musescore.org/en/node/328754

## 2021

2021.12.17 - Hairpin input during Note Entry (similar to slurs)
* https://musescore.org/en/node/327514

2021.10.13 - Duration Editor Plugin
* https://musescore.org/en/node/325455

2021.04.08 - Gonville regression with stem placement
* https://musescore.org/en/node/319778

2021.02.21 - Original Gonville actually has its own curly brace
* https://musescore.org/en/node/317850

2021.02.10 - Fix #275483: Give [playback cursor] a distinct color preference
* https://github.com/musescore/MuseScore/pull/7458

2021.02.09 - Fix #316504: Update MusicXML Import of Fretboard Diagrams
* https://github.com/musescore/MuseScore/pull/7455

2021.02.07 - SVG Export - Z-order and Staff Type Changes issue
* https://musescore.org/en/node/86686#comment-1060361
* https://musescore.org/en/node/317084
* https://github.com/musescore/MuseScore/pull/7443 [Closed/Merged into "3.7"]

2021.02.04 - Adding Intervals don't honor measure accidental alterations [_Fixed in personal_]
* https://musescore.org/en/node/316970


2021.01.09 - Text Frame: guarantee page associated with system
* https://musescore.org/en/node/315338
* 2021.01.22 - https://musescore.org/en/node/316072

2021.01.06 - Palette Search and Escape (newer behavior: needing two escape sequences)
* https://musescore.org/en/node/315208

## 2020

2020.03.25 - Fix #298126: added the ability to rotate and offset instrument names [Never merged]
* https://github.com/musescore/MuseScore/pull/5868

2020.12.23 - Onscreen keyboard options (keep last played + don't show highlighted note while in playback)
* https://musescore.org/en/node/314702 [_Fixed in personal_]

2020.12.15 - Image capture: "Auto-resize to page" misbehaves
* https://musescore.org/en/node/314437

2020.12.06 - Onscreen keyboard only shows parent note/chord to ornaments/tremolos [_Fixed in personal & 3.7_]
* https://musescore.org/en/node/314060

2020.12.03 - Suggestion: give begin and end barlines their own subtype
* https://musescore.org/en/node/313952

2020.11.23 - **Fix #313433: Update line-style bracket to not extend vertically beyond staff/system**
* https://github.com/musescore/MuseScore/pull/6907

2020.11.14 - **Fix #312959: Implement New Navigation Commands**
* https://github.com/musescore/MuseScore/pull/6858

2020.11.02 - **Fix #312442: Fix palette search shortcut functionality**
* https://github.com/musescore/MuseScore/pull/6802

2020.11.01 - Editing text line causes inspector to jump if Inspector requires horizontal scrollbars
* https://musescore.org/en/node/312436 [Still happens in 3.x]

2020.10.18 - **Fix #311924: Update selection for on-screen keyboard after issuing transposition shortcut**
* https://github.com/musescore/MuseScore/pull/6695

2020.10.16 - **Fix #309322: Glissandos collide with double-digit start fretmarks**
* https://github.com/musescore/MuseScore/pull/6680
* Merged 2021.02.11

2020.09.28 - Fretboard diagram multiple dots don't include open string
* https://musescore.org/en/node/311039

2020.09.12 - Cross-staffed notes may collide with rests
* https://musescore.org/en/node/310370
* PR: https://github.com/musescore/MuseScore/pull/7004

2020.09.09 - **Fix #310223: Select Similar Beat not working with shortened measures**
* https://github.com/musescore/MuseScore/pull/6547

2020.08.21 - Look at absolute velocity of note [request]
* https://musescore.org/en/node/309431



2020.08.07 - Background image online: stacking order (SVG z-order)
* https://musescore.org/en/node/308662

2020.07.25 - Slur Situations
* https://musescore.org/en/node/308260

2020.07.11 - Gonville's Bracket
* https://musescore.org/en/node/30774
* 2020.08.13 - https://github.com/musescore/MuseScore/pull/6445

2020.07.08 - Fix #307323: Vertical-frame dragging with vertical-scrolling performs
* https://github.com/musescore/MuseScore/pull/6308
* https://musescore.org/en/node/307323
* https://musescore.org/en/node/307226 - Vertical frame drag bug

2020.07.03 - Highlighted slur spanning multiple systems [_Fixed in MSS4_]
* https://musescore.org/en/node/307480

2020.06.17 - Inconsistency with range-selection [_Fixed in personal_]
* https://musescore.org/en/node/306882

2020.06.15 - Inconsistency with Re-pitch mode [_Fixed in personal_]
* https://musescore.org/en/node/306803

2020.06.15 - Suggestion: Have voice-selection in note entry select an element in that voice to allow left/right [_Fixed in personal_]
* https://musescore.org/en/node/306793

2020.05.18 - Centered-text line [_Fixed in personal_]
* https://musescore.org/en/node/305612

2020.05.12 - [MU4 Issue] PRs from 3.x to be merged into / ported to master #6079 (Reminder that master had "broken off" from 3.x before this
* https://github.com/musescore/MuseScore/issues/6079

2020.05.08 - Fix off-centered glissando text merged
* https://github.com/musescore/MuseScore/pull/6064
* Mentioned (2019.05.30) - https://musescore.org/en/node/289952

2020.04.14 - Pedal On/Off shouldn't be immediate for compatibility reason (Merged) (Initial post: 2017.01.02)
* https://github.com/musescore/MuseScore/pull/5788 

2020.04.03 - Repetition command of chords doesn't tie across bar-lines correctly [_Open_]
* https://musescore.org/en/node/303347 [Not resolved]

2020.04.02 - Octave of note-input (bug)
* https://musescore.org/en/node/303256

2020.03.19 - Disappearing hook while editing slur node
* https://musescore.org/en/node/302571

2020.03.14 - Palette Search: filters palettes but not items 
* https://musescore.org/en/node/302372 [Fixed in 3.5]

2020.03.11 - The WHO (World Health Organization) characterizes the "outbreak" as a pandemic. In California, because of a "high burden of cases", a lockdown order was announced on March 19, 2020.

2020.02.23 - Enable Above/Below positioning for more elements while in edit mode ('x' shortcut)
* https://musescore.org/en/node/301509

2020.02.17 - Skipping a measure when issuing [next measure] command under certain circumstances
* https://musescore.org/en/node/301226

2020.02.04-08 - Search defaults to selection of text
* https://github.com/musescore/MuseScore/pull/5670

2020.02.04 - [minor] Top of treble clef cut when printing
* https://musescore.org/en/node/300603

2020.02.02 - Would anyone be against clearing the palette search when initiating search by its keyboard command?
* https://musescore.org/en/node/300485

2020.01.25 - (Aside): JSON & his pet frog Fred...
* https://musescore.org/en/node/300146

2020.01.24 - **Fix #295235: Same Beat and Measure (Select All Similar Filter)**
* https://github.com/musescore/MuseScore/pull/5637
* 2019.10.04 (First mentioning) https://musescore.org/en/node/295235#comment-973622

2020.01.20 - **Fix #68431: Extra Default Zoom Preferences**
* https://github.com/musescore/MuseScore/pull/5623
* Updated 2020.05.06
* Merged 2020.06.06


2020.01.18 - **Fix #299829**: Implement extra navigation shortcuts
* Go to top staff
* Go to empty trailing measure of current staff/or entire score
* Go to next/previous sytem
* https://github.com/musescore/MuseScore/pull/5620
* Manually merged around 2020.06.06 and rebased to "master" merged 2020.08.11

2020.01.17 - Next/Prev Measure doesn't keep current voice
* https://musescore.org/en/node/299792

2020.01.11 - Slur behavior observations:
* https://musescore.org/en/node/299550

2020.01.09 - Next/Previous System command: opinion
* https://musescore.org/en/node/299475
* Initial PR not used: https://github.com/musescore/MuseScore/pull/5596

2020.01.02 - **Diatonic pitch up/down (keep degree alterations) shortcuts**
* https://musescore.org/en/node/299191
* Merged 2020.06.06 into 3.x
* Merged 2021.02.11 into master

2020.01.01 - Default accidentals observation
* https://musescore.org/en/node/299173

## 2019

2019.12.28 - **Fix #295257: Page-Width shortcut with previous zoom-level toggle** 
* https://github.com/musescore/MuseScore/pull/5564

2019.12.28 - Slur y-position on beam-side too far away:
* https://musescore.org/en/node/299028

2019.12.22 - Note Lengths of instruments in Piano Roll Editor
* https://musescore.org/en/node/298804

2019.12.20 - Keyboard shortcut changes:
* Transpose up/down on range selection
* Non-Chromatic "staff" up/down while keeping degree alterations
* Page-width / Previous Zoom command: https://musescore.org/en/node/298839
* Apply accidental state to [add-interval] commands [https://musescore.org/en/node/298121] Merged 2019.12.25
* (https://musescore.org/en/node/298732)

2019.12.08 - **Introducing Telemetry in the Notation Software**
* https://musescore.org/en/telemetry

2019.12.04 - Suggestion: allow user-definable size of offsetting for up/down arrows
* https://musescore.org/en/node/298129

2019.12.02 - Key signatures only applying to one-staff when single element (non-range) selected
* https://musescore.org/en/node/297979

2019.11.24 - Tuplets do not move with arrow keys when selected (Maybe a centered third node?)
* https://musescore.org/en/node/297596

2019.11.23 - Palette search command (shortcut) not engaging when palette is floating
* https://musescore.org/en/node/297509

2019.11.23 - Erasure of palette search string in 3.3 is much more inefficient (time-consuming) than 3.2.3
* https://musescore.org/en/node/297512

2019.11.22 - Accessibility and Fingering (passing through grace notes)
* https://musescore.org/en/node/297503

2019.11.21 - Feature Request: New set of shortcut commands to "apply" accidentals in note-entry. (3.3 had converted to accidentals being "pre-toggles")
* https://musescore.org/en/node/297458
* 2020.11.24 - https://github.com/musescore/MuseScore/pull/6921  Never implemented, so did it myself here

2019.11.10 - First time becoming aware of note anchored lines
* https://musescore.org/en/node/296845

2019.11.03 - Idea: Export multiple MSCZ based on section breaks of one score
* https://musescore.org/en/node/296514

2019.10.26 - SVG Import for text
* https://musescore.org/en/node/296138

2019.10.04 - Shortcut: Page-width with toggling between it and previous zoom level.
* https://musescore.org/en/node/295257

2019.10.04 - Select Similar Elements: Same Beat
* https://musescore.org/en/node/295235

2019.10.02 - Note-Entry: a few suggestion for changes - Alt-L/R while in N.E, Automatic edit mode for lines... 
* https://musescore.org/en/node/295190 

2019.10.01 - Dmitri updates some palette search command functionality (3.3)
* https://musescore.org/en/node/294961

2019.09.29 - Suggestion: Transpose "Current Range Selection" Up/Down [_Fixed]
* https://musescore.org/en/node/295020

2019.09.27 - Stay cross-staffing (and toggle button/status bar indication of cross-staffing)
* https://musescore.org/en/node/294953

2019.09.26 - Palette Search doesn't utilize Escape Shortcut as definable by the user
* https://musescore.org/en/node/294947

2019.09.20 - Searchable Special Characters
* https://musescore.org/en/node/294713

2019.09.19 - Slight delays (ultimately due to inspector doing something) 
* https://musescore.org/en/node/294660
* https://musescore.org/en/node/294624

2019.09.05 - Selection after "Split measure before selected note/rest"
* https://musescore.org/en/node/294116

2019.09.05 - Slurring while in Note-Entry doesn't work in Insert mode
* https://musescore.org/en/node/294111

2019.08.28 - Palette Mishap in 3.2.3 using keyboard
* https://musescore.org/en/node/293864

2019.08.25 - Next system shortcut
https://musescore.org/en/node/293732

2019.08.14 - Enter should emplace ornament/element from Master Palette
* https://musescore.org/en/node/293363
* (2019.12.25) - Merged: Fix #293363: apply master palette elements with Enter
* https://github.com/musescore/MuseScore/pull/5514

2019.08.14 - Hiding/Showing system bar lines non-update
* https://musescore.org/en/node/293321

2019.08.14 - Cresc./Dim. during note-entry
* https://musescore.org/en/node/293331

2019.08.10 - Apply/OK of Preferences is very slow
https://musescore.org/en/node/293203

2019.08.09 - Allow user to select beams with keyboard, and to get out of the selection via keyboard [
* https://musescore.org/en/node/293150

2019.08.07 - Post grace-note offsetting affects base chord position (Fixed in Mu4) (3.7 need backport?)
* https://musescore.org/en/node/293082
* https://musescore.org/en/node/293327

2019.08.07 - Beam does not consider grace notes in between
https://musescore.org/en/node/293076

2019.08.06 - Auto-placement with slurs & tuple-bracket
* https://musescore.org/en/node/293026
* https://musescore.org/en/node/280312

2019.08.06 - Tuple brackets: up & down lines
* https://musescore.org/en/node/293065

2019.08.04 - (Aside) Starting statements with "So"... seemed to be a "trend" on the internet back then, along with the Howevers without commas as if mechanically translated, let alone the b.s. vibes of "i am an user"
* https://musescore.org/en/node/292953

2019.08.02 - DAW Integration - Mentioning of Reaper auto-reload of external MIDI files exported via MuseScore
* https://musescore.org/en/node/279474#comment-937513

2019.07.16 - Names of cells within palettes are lost when copying to other palettes
* https://musescore.org/en/node/292222

2019.03.14 - cross-measure beams by default via time-signature
* https://musescore.org/en/node/302331

2019.03.11 - Chord: Switch Voice & Lose Arpeggio/Articulation
* https://musescore.org/en/node/285740

2019.02.22 - Show invisible doesn't work for certain elements until next layout
* https://musescore.org/en/node/284619#comment-985822

2019.02.20 - Let Ctrl+click cycle through selection of overlapping elements
* https://musescore.org/en/node/284493

## 2018

2018.04.11 - (Aside) - **Cakewalk by Bandlab** released
https://blog.bandlab.com/cakewalk-by-bandlab-press-release/

2018.04.05 - (Aside) - reference to **Magenta tensorflow** piano transcriber to MIDI
https://musescore.org/en/node/271077

2018.04.01 - (Aside) - Sending CC Messages 
https://musescore.org/en/node/270961

2018.03.27 - (Aside) - **MuseScore 2.2.1** is released

2018.03.25 - Toggle above/below in chord building
* https://musescore.org/en/node/270667

2018.03.14 - True dotted lines
* https://musescore.org/en/node/270337
* Merged 2020.11.19 - https://github.com/musescore/MuseScore/pull/6349

2018.03.10 - First system-indent with Hide Empty Staves.
* https://musescore.org/en/node/270206

## 2017

2017.10.29 - Mirrored notehead stem alignment
* https://musescore.org/en/node/262400

2017.08.12 - Inline Forum MSCZ files
* https://musescore.org/en/node/244326

2017.03.09 - Indent when Hide Empty Staves
* https://musescore.org/en/node/270189
* https://musescore.org/en/node/270206

2017.02.20 - Tremolo Arpeggios [_Personal build_]
* https://musescore.org/en/node/175441

2017.02.20 - fix #175461 Shift+W and Shift+Q to inc/dec duration to next dotted or undotted duration
* PR: https://github.com/musescore/MuseScore/pull/3013
* 2017.02.17 - (My post) https://musescore.org/en/node/174726
* 2016.08.23 - (Previous duplicate) https://musescore.org/en/node/122081

2017.02.17 - Lilypond fonts  [https://github.com/OpenLilyPondFonts]
* https://musescore.org/en/node/174666

2017.02.03 - Note Preview isn't taking into consideration the velocity
* https://musescore.org/en/node/167006

2017.01.18 - Undo omits previous feathered beam
https://musescore.org/en/node/164341

2017.01.09 - Color selection of playback cursor.
* https://musescore.org/en/node/154811
* (2017.09.29) https://musescore.org/en/node/255551 (Was closed erroneously automatically 2018.06.14)
* (2018.05.02) https://github.com/musescore/MuseScore/pull/3651 (Provides adv. preferences tab, but no cursor color)

2017.01.05 - Fretboard diagram (fret number)
* https://musescore.org/en/node/154096

## 2016

2016.12.25 - Copying and pasting italicized or emboldened text
* https://musescore.org/en/node/152381 (By 2020.09.12 - No response)

2016.12.16 - Lines/Pedal marks/Trill lines error with Inspector options when first applied
* https://musescore.org/en/node/150381

2016.12.07 - Polychords:
* https://musescore.org/en/node/150046

2016.11.27 - Exporting with canvas image/color
* https://musescore.org/en/node/147236
* Issue: (2019.08.15) https://musescore.org/en/node/293370
* PR (2020.04.13) https://github.com/musescore/MuseScore/pull/5935
* PR (2021.02.12) https://github.com/musescore/MuseScore/pull/7500
* Brought into "3.x" after 3.6.2 was closed

2016.10.15 - Section break and repeat barlines
* https://musescore.org/en/node/137516
* https://musescore.org/en/node/32696 (2014.09.09)
* 2022.11.02, haha -https://github.com/musescore/MuseScore/issues/14262

2016.10.14 - Zooming with a focus on selection
* https://musescore.org/en/node/137411

2016.09.17 - Midi velocity programming (First entertained maybe attempting to contribute)
* https://musescore.org/en/node/125016 

2016.09.14 - Velocity Preview [Personal: Piano tutor panel] 
https://musescore.org/en/node/124636

2016.08.26 - Classical Numerical Fonts 
* https://musescore.org/en/node/138976

2016.08.03 - "Rest input mode" (Apparently right clicking was implemented some time but don't know when)
* https://musescore.org/en/node/127096

2016.07.28 - Edit Drumset APPLY button doesn't work
* https://musescore.org/en/node/119691

2016.06.07 - True "dotted" lines
* https://musescore.org/en/node/114371
* https://musescore.org/en/node/269157 (2018.02.06 Repost)

2016.05.09 - Shortcuts not working for sub-beaming 16th and 32nd notes
* https://musescore.org/en/node/110386
* https://github.com/musescore/MuseScore/pull/5321 (2019.09.16)
* https://github.com/musescore/MuseScore/pull/5685 (2020.02.09)

2016.05.04 - Allow correct playback of cross-staff/voice arpeggios
* https://musescore.org/en/node/65806

2016.05.03 - First personal post/question to MuseScore - "Horizontal Flag Flip" 
* https://musescore.org/en/node/109706