# φZ-1019 Native Quick Start Guide

Version: 1.0.0

![Editor](img/phiz1019_editor_modern.png)

φZ-1019 Native (hereafter referred to as φZ-1019) is a VST instrument inspired by the Phase Distortion (PD) synthesis used in the CASIO CZ series.
Its parameters correspond to the functions of the same names on the CASIO CZ-101.

Note: φZ-1019 is unofficial software developed independently by an individual.
It is not affiliated with, endorsed by or sponsored by CASIO COMPUTER CO., LTD.

---

## 1. Getting Started

### Requirements
- Windows 11
- A DAW that supports VST3

φZ-1019 has been tested in the following environment.
It may work in other DAWs, but this is not guaranteed.

- Fender Studio Pro 8.2.1.115414 (Built on Nov 6 2026)

### Installation
1. Copy the `phiz1019native.vst3` folder to `C:\Program Files\Common Files\VST3\` (or to a plug-in folder your DAW scans).
2. Rescan plug-ins in your DAW.
φZ-1019 appears in your DAW under the vendor name `Nareshika Works` and the plug-in name `PhiZ1019Native`.
3. \[Optional\] Load the factory presets.
    1. Open φZ-1019 in your DAW. The [Editor screen](#3-editor-screen) appears; click the [Tone Select Section](#02-tone-select-section) (where the preset names are shown).
    2. The [Browser screen](#4-browser-screen) opens; click the `Import` button.
    3. In the file dialog, select the `*.vstpreset` files in the `Presets` folder of the distributed zip file (you can select several files at once).
    4. Click the `Done` button to add the selected presets to the preset list.

---

## 2. Overview

### Screens
φZ-1019 has three screens: the [Editor screen](#3-editor-screen) for editing parameters, the [Browser screen](#4-browser-screen) for managing presets (selecting, adding and deleting them), and the [Option screen](#5-option-screen) for viewing information and selecting the skin and display size.

Switch between the Editor and Browser screens by clicking the [Tone Select Section](#02-tone-select-section), or by pressing `Shift` + {`e`|`b`} (e: Editor, b: Browser).
While the Browser screen shows the preset list, `Esc` or `Enter` also returns to the Editor screen.

|![Editor](img/phiz1019_editor_modern.png)|![Browser](img/phiz1019_browser_modern.png)|
|:---:|:---:|
|Editor screen: set the parameters of a tone|Browser screen: select, add and delete presets|

### Skins
φZ-1019 has two skins, `Modern` and `Vintage`.
Switch skins on the [Option screen](#5-option-screen), or by pressing `Shift` + {`m`|`v`} (m: Modern, v: Vintage).

|![Modern skin](img/phiz1019_editor_modern.png)|![Vintage skin](img/phiz1019_editor_vintage.png)|
|:---:|:---:|
|Modern|Vintage|

---

## 3. Editor Screen
The Editor screen consists of the following 10 elements.
Parameters that are not used with the current settings (such as an unused Line) are dimmed and cannot be changed.

<table>
<tr>
<td><img src="img/phiz1019_editor_modern.png" alt="Editor" width="100%"></td>
<td><img src="img/phiz1019_editor_modern_component.png" alt="Editor Component" width="100%"></td>
</tr>
</table>

### 01. Title Bar
Shows the plug-in name.
Click it to open the [Option screen](#5-option-screen).

### 02. Tone Select Section
Shows the preset names for the Tone (upper row) and Sub Tone (lower row). The Sub Tone can be selected only when `Sub Tone` is ON in the [Voice Section](#05-voice-section).
The button for the tone currently shown on the Editor screen is lit.
Click the button or preset name for the other tone to display it on the Editor screen.
Click the button or preset name for the tone currently shown to open the [Browser screen](#4-browser-screen).
The previous/next buttons (◀/▶) to the right of a preset name, or `Shift` + {`p`|`n`} (p: Previous, n: Next), load the previous/next preset in the preset list.
A preset with unsaved edits is marked with `*` to the left of its name.

### 03. Oscilloscope
Shows the output waveform.

### 04. Volume
Sets the overall volume.
Volume is shared by the Tone and the Sub Tone.

### 05. Voice Section
Sets the voice parameters.
When `Sub Tone` is ON, the Sub Tone plays alongside the Tone.
The parameters of the Voice Section are shared by the Tone and the Sub Tone.
All other parameters, except Volume, are set independently for the Tone and Sub Tone.

### 06. Tune Section
Sets the pitch of the tone currently shown.

### 07. Line Section
Sets the Line parameters.

### 08. Vibrato Section
Sets the vibrato parameters.

### 09. Waveform Section
Sets the basic waveforms for each Line.

### 10. EG Section
Sets the DCO/DCW/DCA envelope generators (EGs) for each Line.
Click `LINE 1`/`LINE 2` in the [Waveform Section](#09-waveform-section) to collapse the EG Section.

---

## 4. Browser Screen
The Browser screen consists of the following 6 elements.
For the elements shared with the Editor screen, only the differences are described.

<table>
<tr>
<td><img src="img/phiz1019_browser_modern.png" alt="Browser" width="100%"></td>
<td><img src="img/phiz1019_browser_modern_component.png" alt="Browser Component" width="100%"></td>
</tr>
</table>

### 01. Title Bar
Same as on the Editor screen.

### 02. Tone Select Section
A preset selected in the [Preset List](#13-preset-list) is loaded into the currently selected tone (Tone or Sub Tone), whose button is lit.
Click the preset name of the other tone to switch the target.

### 04. Volume
Same as on the Editor screen.

### 11. Status Bar
Shows the status of the Browser screen, such as operation prompts and error messages.

### 12. Operation Bar
Use this bar to perform operations such as adding and deleting presets.
When you click a button, the [Status Bar](#11-status-bar) shows how to proceed.

#### `New`
Creates a new preset.

#### `Import`
Adds presets by copying `*.vstpreset` files.
You can select several files at once, or drag and drop files from Windows Explorer.

#### `Save`
Saves your edits, overwriting the current preset.
You can also press `Ctrl` + `s` on the Editor screen to save.
If you save the Tone while `Sub Tone` is ON, the Tone and Sub Tone combination is saved as part of the preset.

#### `Save As`
Saves your edits as a new preset.
You can also do this by pressing `Ctrl` + `Shift` + `s` on the Editor screen.

#### `Rename`
Renames a preset.

#### `Delete`
Deletes a preset.

### 13. Preset List
Shows the preset list.
Click a preset name to load it into the selected tone (Tone or Sub Tone). Clicking the selected preset again returns to the Editor screen.
If you have unsaved changes, clicking a preset name discards them.

While the Sub Tone is selected, clicking an empty area of the Preset List clears the Sub Tone's preset.
Right-click a preset name to open a context menu with commands such as `Show in Explorer`.
A preset whose file cannot be found is marked `missing`, and one that cannot be read is marked `unreadable`.

---

## 5. Option Screen
Click the [Title Bar](#01-title-bar) to open this screen.
It displays information such as the version and license, and lets you select the skin (`Skin`) and display size (`Size`).

![Option](img/phiz1019_option_modern.png)

---

## 6. MIDI CC
All parameters on the Editor screen can be controlled via MIDI CC.
CC values (0..127) are scaled to the range of each parameter.

In φZ-1019, the Tone and Sub Tone have the same set of parameters, as do LINE 1 and LINE 2.
Each corresponding parameter therefore uses a single CC number.
Before controlling the parameters of a tone or Line, select the target tone using CC 35 (0..63: Tone, 64..127: Sub Tone) and the target Line using CC 3 (0..63: LINE 1, 64..127: LINE 2).
CCs whose scope is "Tone" in the table act on the tone selected with CC 35, and CCs whose scope is "Line" act on the Line selected with CC 3 within that tone.
CCs whose scope is "Global" are not affected by CC 35 or CC 3.

The Tone's preset can be changed with Program Change messages.

| CC | Parameter | Scope | Value |
|---|---|---|---|
| 3 | Target Line | Global | LINE 1, LINE 2 |
| 7 | Volume | Global | 0..127 |
| 9 | Line Select | Tone | 1, 2, 1+1', 1+2' |
| 14..21 | DCO EG Rate 1..8 | Line | 0..99 |
| 22..28 | DCO EG Level 1..7 | Line | 0..99 |
| 29 | DCO EG Sus | Line | OFF, 1..7 |
| 30 | DCO EG End | Line | 2..8 |
| 31 | Tune Oct | Tone | -1, 0, +1 |
| 35 | Target tone | Global | Tone, Sub Tone |
| 41 | Sub Tone | Global | OFF, ON |
| 46..53 | DCW EG Rate 1..8 | Line | 0..99 |
| 54..60 | DCW EG Level 1..7 | Line | 0..99 |
| 61 | DCW EG Sus | Line | OFF, 1..7 |
| 62 | DCW EG End | Line | 2..8 |
| 63 | DCW KF | Line | 0..9 |
| 76 | Vibrato Rate | Tone | 0..99 |
| 77 | Vibrato Depth | Tone | 0..99 |
| 78 | Vibrato Delay | Tone | 0..99 |
| 79 | Sub Vol | Global | 1..9 |
| 80 | Tune Fine | Tone | -100..0..+100 |
| 81 | Modulation | Tone | OFF, Ring, Noise |
| 82 | Vibrato | Tone | OFF, ON |
| 83 | Vibrato Wave | Tone | 1..4 |
| 85 | Detune Oct | Tone | -3..0..+3 |
| 86 | Detune Note | Tone | -11..0..+11 |
| 87 | Detune Fine | Tone | -60..0..+60 |
| 88 | Sub Tone Preset | Global | 0..127 |
| 89 | Waveform 1st | Line | 1..8 |
| 90 | Waveform 2nd | Line | OFF, 1..8 |
| 102..109 | DCA EG Rate 1..8 | Line | 0..99 |
| 110..116 | DCA EG Level 1..7 | Line | 0..99 |
| 117 | DCA EG Sus | Line | OFF, 1..7 |
| 118 | DCA EG End | Line | 2..8 |
| 119 | DCA KF | Line | 0..9 |
| 126 | Mono | Global | Any |
| 127 | Poly | Global | Any |

---

## 7. License and Credits
- Developer: Louis YOSHINAGA
- Website: https://github.com/LouisYOSHINAGA/phiz1019native
- Contact: 9dutat.e@gmail.com
- License: φZ-1019 is free to use.
Both individuals and organizations may use it for music production.
However, redistribution or use as a sound source (e.g., in sample libraries) requires the author's permission.
For details, see the accompanying `LICENSE`.
- Third-party software: Steinberg VST 3 SDK (MIT License), VSTGUI (BSD 3-Clause License), stb_textedit (MIT License)
For the full license texts, see the accompanying `THIRD_PARTY_NOTICES.txt`.
- VST is a trademark of Steinberg Media Technologies GmbH, registered in Europe and other countries.
- Other product names are trademarks or registered trademarks of their respective owners.
