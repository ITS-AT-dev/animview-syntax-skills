# AnimView Full Command Reference

This file contains the complete parameter specification for every AnimView command. Parameter types are listed under each command, followed by an example.

## Type legend

| Type | Meaning |
|------|---------|
| integer | Absolute pixel coordinate or integer value |
| +/-integer | Relative offset from last `setxy` |
| word | Unsigned 16-bit integer |
| byte | 0–255 |
| float | Floating-point number |
| anim_color | Named color code or `{BBGGRR}` hex — see SKILL.md |
| fontstyle | N / B / I / U / S (combinable) |
| btntype | `?` / `!` / `#` / `^` |
| pipetype | 1–7 |
| trapeztype | 1–2 |
| logic | LTRUE / LFALSE |
| string[n] | Quoted string, max n chars |
| signalinfo | `I` or inline `I[01=name ...]` |

---

## addpanelbutton

Add a button to the panel area (outside main canvas).

```
addpanelbutton width caption hint btn_color picture close_after_action action_type executable cmdline_params default_dir
```

| Param | Type | Notes |
|-------|------|-------|
| width | integer | Button width in px |
| caption | string | Button label |
| hint | string | Tooltip text |
| btn_color | anim_color | |
| picture | string | Bitmap filename |
| close_after_action | boolean | TRUE/FALSE |
| action_type | integer | TMOS action code; 100 = launch executable |
| executable | string | Used when action_type=100 |
| cmdline_params | string | Command-line arguments |
| default_dir | string | Working directory |

```
addpanelbutton 50 "GT1" "Switch to GT1" UC "test.bmp" TRUE 100 animview.exe "/file= /unit=..." ""
```

---

## animcaption

Set the window title bar text.

```
animcaption "Window caption"
```

---

## arc

Draw an arc (portion of an ellipse).

```
arc X1 Y1 X2 Y2 X3 Y3 X4 Y4 color
```

(X1,Y1)–(X2,Y2) = bounding rect; (X3,Y3)–(X4,Y4) = arc start/end points.

```
arc 100 200 +20 +20 +10 +20 +10 0 {000000}
```

---

## bitbtn

Action button that is visible when `signalname == signalstate`.

```
bitbtn x y font_color btn_width btn_height "caption" signalname = signalstate "picture" btntype fonttype fontsize fontstyle pic_location edit_location visible
```

| Param | Type | Notes |
|-------|------|-------|
| x, y | integer | Top-left position |
| font_color | anim_color | Caption text color |
| btn_width, btn_height | word | Size in px |
| caption | string | Button label |
| signalname | string[12] | Controlling signal |
| = | literal | Fixed separator |
| signalstate | byte | State value that makes button visible |
| picture | string | Optional bitmap (use `""` for none) |
| btntype | btntype | `?` execute required, `!` no execute |
| fonttype | string | Font name e.g. `"Arial"` |
| fontsize | byte | Point size |
| fontstyle | fontstyle | |
| pic_location | location | `R/L/T/B` — picture side |
| edit_location | location | `R/L/T/B` — edit field side |
| visible | logic | `T`/`F` — initial visibility |

```
bitbtn 100 100 BK 80 50 "Test" L4 = 1 "testpic.bmp" ! "Arial" 8 B L B T
```

---

## box

Draw a hollow rectangle.

```
box x1 y1 color x2 y2
```

```
box 100 200 {000000} +20 +20
```

---

## cact

Define a clickable action region.

```
cact region_type region_points close_after_action action_type executable cmdline default_dir
```

| Param | Type | Notes |
|-------|------|-------|
| region_type | char | `R`=rectangle, `P`=polygon |
| region_points | string | `"x1,y1,x2,y2,..."` comma-separated coords |
| close_after_action | boolean | |
| action_type | integer | TMOS action |
| executable | string | |
| cmdline | string | |
| default_dir | string | |

```
cact P "10,10,200,10,200,100,10,100" TRUE 100 animview.exe "/file=x" ""
```

---

## chart

Embed a trend/historian chart widget.

```
chart x y x1 y1 "chartfile.tee" chart_type "from_time" "to_time" plot_type [window_width]
```

| Param | Type | Notes |
|-------|------|-------|
| x, y | integer | Top-left |
| x1, y1 | integer | Bottom-right |
| chartfile | string | Filename in `\trend\anim` directory |
| chart_type | enum | `TREND` / `STATIC` / `HISTORIAN` |
| from_time | string | e.g. `"now-2"` |
| to_time | string | e.g. `"now"` |
| plot_type | enum | `ADD` / `FIFO` |
| window_width | integer | Data point count (for FIFO) |

```
chart 250 50 +750 +225 "n_exhaust.tee" TREND "now-2" "now" FIFO 60
```

---

## cir

Draw a hollow circle.

```
cir x1 y1 color r
```

```
cir 100 200 {000000} +20
```

---

## clickreset

Set the timeout (ms) for a command execute to wait.

```
clickreset 5000
```

---

## cmd1

Analog command button (set a signal value on click).

```
cmd1 x y char_count rows btntype set_signal = set_value state_signal signalstate "caption_row1" "caption_row2"
```

| Param | Type |
|-------|------|
| char_count | word |
| rows | word |
| btntype | btntype |
| set_signal | string[12] |
| set_value | word |
| state_signal | string[12] |
| signalstate | byte |

```
cmd1 250 50 8 2 # L4 = 1 L4 1 "Set" " "
```

---

## combm

Combustion monitor widget (specialized multi-signal display).

```
combm x y x1 y1 combustors exhaust_tcs "tc_prefix" color1 color2 color3 color4 "signame_power" "signame_breaker" max_power_MW
```

```
combm 620 295 80 250 6 21 "TTXD1_" BK {0000AA} {0000DD} {0000FF}.{FFFFFF} DWATT L52GX 70
```

---

## createeventviewer

Draw an event/alarm table.

```
createeventviewer xpos ypos rows what_to_show "bus_list" ack_mask hide_mask scale_factor
```

| Param | Type | Notes |
|-------|------|-------|
| what_to_show | enum | `PROCESS` / `DIAGNOSTIC` |
| bus_list | string | Comma-delimited bus numbers; supports `[%FILTER%]` |
| ack_mask | decimal | Bitmask for auto-ACK |
| hide_mask | decimal | Bitmask for hidden buttons |
| scale_factor | float | Table scale |

```
createeventviewer 300 200 20 PROCESS "1,2,3" 15 0 1.0
```

---

## cset

Set current pen/draw color.

```
cset {0000FF}.{FFFFFF}
```

---

## e1 / e2

Display the engineering unit string of a signal (preset fonts 1 and 2).

```
e1 x y color signalname
e2 x y color signalname
```

```
e1 120 120 GR FSG
```

---

## executefile

Button that launches an external executable or document.

```
executefile x y color w h "caption" "executable" "params" fonttype fontsize fontstyle
```

```
executefile 120 120 GR 140 30 "Wash Procedure" "notepad.exe" "g:\site\offline.txt" "Arial" 8 B
```

---

## fbox

Filled bar showing a signal value as a percentage of range.

```
fbox x y w h signalname scale_0pct scale_100pct bar_start_color bar_end_color bg_color orientation show_bg_bar show_vg_bar [signalinfo]
```

| Param | Type | Notes |
|-------|------|-------|
| scale_0pct | word | Raw value = 0% |
| scale_100pct | word | Raw value = 100% |
| orientation | char | `H`=horizontal, `V`=vertical |
| show_bg_bar | logic | Show background bar |
| show_vg_bar | logic | Show value bar |

```
fbox 100 200 200 100 FSG 0 25600 {000000} {000000} {000000} H LTRUE LTRUE I
```

---

## fbutton

Button that forces a signal to a fixed value.

```
fbutton x y color w h type force_value signalname
```

| Param | Type | Notes |
|-------|------|-------|
| type | char | `F`=force to value, `U`=unforce point, `A`=unforce all |
| force_value | byte | Value to force (0 or 1 for digital) |

```
fbutton +0 -190 RD 130 20 F 1 L4QAZ
```

---

## fx1 / fx2

Display a 32-bit accumulated value from MSW+LSW signal pair.

```
fx1 x y color signame_MSW signame_LSW multiplier decimals
fx2 x y color signame_MSW signame_LSW multiplier decimals
```

```
fx1 +350 +0 {000000}.{AAAAAA} ACCUM_02_MSW ACCUM_02_LSW 1.0 0
```

---

## getdiagmemory

Read diagnostic memory block.

```
getdiagmemory index unitnumber scanrate processor socket subtype count_bytes_back
```

```
getdiagmemory 1 1 32 C 1 "" 8
```

---

## hot

Embed an inline sub-page (hotspot — loads another .anim file into a region).

```
hot x y x2 y2 animfilename
```

```
hot +350 +0 +140 +50 T9!rolli3
```

---

## hpt1 / hpt2

Display signal value with unit, horizontal layout (preset fonts).

```
hpt1 x y color signalname [signalinfo]
hpt2 x y color signalname [signalinfo]
```

```
hpt1 +350 +0 DF TNH I
```

---

## hptn

Display signal value with unit, horizontal layout (custom font).

```
hptn x y signalname delta_x_val delta_x_unit sig_color val_color unit_color fonttype fontsize fontstyle [signalinfo]
```

```
hptn 100 200 Q96FG 45 45 {000000} {000000} {000000} "its_mkv_small" 10 N I
```

---

## hve1 / hve2

Display engineering unit of signal, horizontal layout (preset fonts).

```
hve1 x y color signalname [signalinfo]
hve2 x y color signalname [signalinfo]
```

---

## hven

Display engineering unit of signal, horizontal layout (custom font).

```
hven x y signalname delta_x_unit val_color unit_color fonttype fontsize fontstyle [signalinfo]
```

```
hven 100 200 Q96FG 45 {000000} {000000} "its_mkv_small" 10 N I
```

---

## incl

Include a sub-page template, passing signal names as parameters.

```
incl filename ( IN_PARAM_01 IN_PARAM_02 ... )
```

Inside the included file, parameters are referenced as `IN_PARAM_01`, etc. Text params use `§` prefix: `"§Label text"`.

```
incl valve.a ( L20FS1X L33FS1O L33FS1C "§Valve 01" )
```

---

## line

Draw a straight line.

```
line x y color x2 y2
```

```
line +350 +0 DF +100 +50
```

---

## ln1 / ln2

Display the long name of a signal (preset fonts).

```
ln1 x y color signalname
ln2 x y color signalname
```

```
ln1 +350 +0 DF L4T
```

---

## lpic

Load and display a bitmap conditionally based on a signal state.

```
lpic x y w h stretch signalname = vis_true_value "filename" transparent t_color_px t_color_py enableback reload_pic
```

| Param | Type | Notes |
|-------|------|-------|
| stretch | 0/1 | Stretch to fit |
| vis_true_value | 0/1 | Signal state that shows image |
| transparent | 0/1 | Enable transparency |
| t_color_px, t_color_py | word | Pixel position to sample transparent color |
| enableback | 0/1 | Enable background |
| reload_pic | 0/1 | Reload from disk each update |

```
lpic 100 100 200 100 0 L28FD = 1 "c_red.bmp" 1 1 1 0 0
```

---

## n1 / n2

Display signal name string (preset fonts).

```
n1 x y color signalname
n2 x y color signalname
```

---

## nn

Display signal name string (custom font).

```
nn x y color signalname fonttype fontsize fontstyle
```

```
nn +350 +0 DF L4T "its_mkv_small" 10 N
```

---

## pgdn / pgup

Link to next/previous page file.

```
pgdn filename
pgup filename
```

```
pgdn unit
```

---

## pie

Draw a filled pie/wedge shape.

```
pie X1 Y1 X2 Y2 X3 Y3 X4 Y4 color
```

Same geometry as `arc` but filled.

```
pie 100 200 +20 +20 +10 +20 +10 0 {000000}
```

---

## pipe

Draw a pipe segment.

```
pipe type x y color length height side_border end_border [angle]
```

| Param | Type | Notes |
|-------|------|-------|
| type | pipetype | 1–7 |
| length | integer | Along primary axis |
| height | integer | Cross-section thickness |
| side_border | 0/1 | Draw side caps |
| end_border | 0/1 | Draw end caps |
| angle | integer | Degrees (for type 7) |

```
pipe 1 100 200 {9B0000} 50 10 1 0
```

---

## polygon

Draw a filled polygon.

```
polygon n_points bordercolor fillcolor x1 y1 x2 y2 ... xn yn
```

```
polygon 8 {000000} {9B0000} +110 +33 +20 +25 0 +15 ...
```

---

## popup

Open a floating sub-page popup.

```
popup x y width height filename
```

```
popup 100 100 +20 +20 s_popup01
```

---

## s7hw

Define Siemens S7 hardware signal block.

```
s7hw x y 0 Type start_dbmem_address count_signals "hw_name_prefix" start_signal_number
```

```
s7hw 200 580 0 DI 16 32 "DI_" 1
```

---

## sbox

Draw a solid (filled) rectangle.

```
sbox x y color x1 y1
```

```
sbox 200 580 {9B0000} +110 +33
```

---

## scir

Draw a solid (filled) circle.

```
scir x y color radius
```

```
scir 100 200 {9B0000} +5
```

---

## setcmdperiod

Minimum interval between commands sent (ms).

```
setcmdperiod 100
```

---

## setcsyn

Define a 2-character color synonym.

```
setcsyn synonym display_color printer_color
```

```
setcsyn 01 {000000} {888888}
setcsyn E1 BK GR
```

---

## setdyncsyn

Define a dynamic color synonym that interpolates between colors based on signal value.

```
setdyncsyn synonym start_color end_color printer_color start_value end_value signalname
```

```
setdyncsyn V1 {550000} {0000FF} {888888} 0 32768 WTOC1
```

---

## setdiagmemsize

Set number of diagnostic memory blocks.

```
setdiagmemsize 1
```

---

## setlinkbutton

Configure a link button.

```
setlinkbutton button filename [xpos] [ypos] [center] "hint" closemyself
```

```
setlinkbutton 0 "menu"
```

---

## setmaxdigits

Maximum number of digits for numeric display.

```
setmaxdigits 7
```

---

## setpen

Set pen width and style.

```
setpen width style mode
```

**style**: solid · dash · dot · dashdot · dashdotdot  
**mode**: copy · or · xor · andnot

```
setpen 2 solid copy
```

---

## setsyn

Create a signal alias, computed signal, or text constant.

```
setsyn alias signalname [metric_gain metric_offset "metric_unit" metric_dec eng_gain eng_offset "eng_unit" eng_dec "longname"]
```

Special forms:
- Alias: `setsyn tempvar TTXM`
- Computed: `setsyn CALCTTXM "( TTXM * 2 )" 1138 -18 "deg C" 1 2048 0 "deg F" 1 "double TTXM"`
- Inverted: `setsyn flashsig "( not flashsig )"`
- Constant text: `setsyn label "§Custom Text"`
- Internal signal: `setsyn internalsig @TIME_SECOND`

---

## setupdaterate

Set page refresh rate in ticks.

```
setupdaterate 4
```

---

## setvar

Define a variable mapped from diagnostic memory.

```
setvar varname varindex memblocknr mem_offset vartype calc_gain calc_offset decimals "unit" "longname"
```

```
setvar test1 1 1 04 C4 1 0 0 "counts" "test var nr 1"
```

---

## setvarsize

Set number of variables.

```
setvarsize 1
```

---

## setxy

Move the drawing origin. Subsequent relative coordinates resolve from here.

```
setxy 100 200
```

---

## showmousepos

Display mouse coordinates in the title bar (debug tool). No parameters.

```
showmousepos
```

---

## systimestamp

Display the system timestamp.

```
systimestamp x y color
```

```
systimestamp 100 100 RD
```

---

## text

Draw static text with rotation.

```
text x y angle color "text" fonttype fontsize fontstyle
```

`angle`: 0–360 degrees.

```
text 100 100 0 {9B0000} "test" "its_mkv_small" 10 N
```

---

## textbox

Draw a text box with alignment and background.

```
textbox x y width height align tab "text" text_color bg_color frame_color fonttype fontsize fontstyle
```

**align**: `L`=left · `C`=center · `R`=right

```
textbox 100 100 +100 +100 L 5 "test" {9B0000} {9B0000} {9B0000} "its_mkv_small" 10 N
```

---

## trapez

Draw a trapezoid shape.

```
trapez type x y color length height1 height2 side_border end_border
```

```
trapez 1 100 200 {9B0000} 120 120 60 1 1
```

---

## tx1 / tx2

Display a static text string (preset fonts 1 and 2).

```
tx1 x y color "text"
tx2 x y color "text"
```

```
tx1 100 200 {9B0000}.{FFFFFF} "Values"
```

---

## txl1 / txl2

Display different text based on logic signal state (preset fonts).

```
txl1 x y color logic_signal "true_text" "false_text"
txl2 x y color logic_signal "true_text" "false_text"
```

```
txl1 100 200 {9B0000}.{FFFFFF} L4 "ON" "OFF"
```

---

## txln

Display different text based on logic signal state (custom font).

```
txln x y color logic_signal "true_text" "false_text" fonttype fontsize fontstyle
```

```
txln 100 200 {000000} L4 "GT Running" "GT in Standby" "its_mkv_small" 10 N
```

---

## txn

Display a static text string (custom font).

```
txn x y color "text" fonttype fontsize fontstyle
```

```
txn 100 200 {000000} "test" "its_mkv_small" 10 N
```

---

## unitname / unitnumber

Display the unit name or number from the runtime context.

```
unitname   x y color fonttype fontsize fontstyle
unitnumber x y color fonttype fontsize fontstyle
```

```
unitname 100 100 RD Arial 16 B
```

---

## unittimestamp

Display the unit's timestamp.

```
unittimestamp x y color
```

---

## usepixelres

Use pixel resolution mode. No parameters.

```
usepixelres
```

---

## v1 / v2

Display a signal's numeric value (preset fonts 1 and 2).

```
v1 x y color signalname [signalinfo]
v2 x y color signalname [signalinfo]
```

```
v1 100 100 RD Q96FG I
```

---

## vn

Display a signal's numeric value (custom font).

```
vn x y color signalname fonttype fontsize fontstyle [signalinfo]
```

```
vn 100 100 RD Q96FG "its_mkv_small" 10 N I
```

---

## xyres

**Always the first command.** Sets canvas resolution, background, and window mode.

```
xyres x_resolution y_resolution bg_color bitmap [panel_opt] [window_style] [x] [y] [HIDEUNITINFO]
```

| Param | Notes |
|-------|-------|
| bg_color | Background fill color |
| bitmap | Background image filename (or empty) |
| panel_opt | `"FULLSCREEN"` · `"NOPANEL"` |
| window_style | `"POPUP"` |
| HIDEUNITINFO | Suppress unit info bar |

```
xyres 1000 1000 {FFFFFF} "screen_bg02.bmp" "FULLSCREEN"
```
