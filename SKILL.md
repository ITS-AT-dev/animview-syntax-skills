---
name: animview-syntax
description: >
  Write and edit Animview animated page files using the AnimView custom syntax.
  Use this skill whenever the user wants to create, edit, or understand .anim page
  files for the AnimView UI system, draw elements on an AnimView screen, wire up
  signals to display widgets, or ask how any AnimView command works. Trigger on
  mentions of AnimView, anim files, animview syntax, or requests to draw pages,
  pipes, valves, buttons, signal displays, or trend charts in the AnimView system.
---

# AnimView Syntax Skill

AnimView is a SCADA-style UI system (version 6.0.0.90) that renders animated pages from plain-text script files. Each file is a sequence of commands — one per line — that draw static shapes, live signal displays, buttons, and embedded widgets.

## File structure

A page file is a flat list of commands. Order matters: commands execute top to bottom, and coordinates for later elements can be relative to earlier `setxy` calls.

```
xyres 1000 1000 {FFFFFF} screen_bg02.bmp "FULLSCREEN"
animcaption "GT1 Overview"
setupdaterate 4

setxy 100 100
text +0 +0 0 BK "Exhaust Temp" "Arial" 10 B
v1  +120 +0 rd Q96FG I
```

## Signal mapping pattern (signalmap)

**Always use meaningful dummy tag names in a page script.** Real control-system signal names (like `Q96FG`, `L4T`) are cryptic and unit-specific. Instead, write the page using descriptive names, and map them to real signals in a separate `signalmap.a` file included at the top of the page.

**signalmap.a** — one `SETSYN` per signal used in the page:
```
; signalmap.a — maps page dummy tags to real control system signals
SETSYN  EXHAUST_TEMP    Q96FG
SETSYN  SPEED_REF       TNH
SETSYN  SPEED_ACT       TNHA
SETSYN  LOAD_MW         DWATT
SETSYN  BREAKER_CLOSED  L52GX
SETSYN  TRIP_SIGNAL     L86G
SETSYN  SP_VALUE        REG1_SP_VAL
SETSYN  SP_REF          REG1_SP_REF
```

**Page script** — uses only the dummy tags:
```
incl w_definitions
incl signalmap               ; load signal mappings — before any widget

setxy 100 100
incl w_value ( EXHAUST_TEMP (1) (0) )
line  +0 +0  WW  +30 +0
setxy +30 +0
incl w_value ( SPEED_ACT (1) (0) )
```

**Why this matters:**
- Pages are self-documenting — `EXHAUST_TEMP` is instantly readable, `Q96FG` is not
- The same page layout works across multiple units by swapping `signalmap.a`
- Signal renaming in the control system only requires editing the map, not the page

**Naming convention for dummy tags:** use `UPPER_SNAKE_CASE`, descriptive of what the signal represents functionally (e.g. `FUEL_FLOW`, `IGV_POSITION`, `COOLANT_TEMP`), not what hardware register it comes from.

## Coordinate system

- **Absolute**: plain integers → `100 200`
- **Relative** (offset from last `setxy` position): prefix with `+` or `-` → `+50 -10`

Use `setxy x y` to anchor a new origin; subsequent relative coords resolve from that point.

## Color (`anim_color`)

Named colors (stored as BGR internally):

| Code | Color      | Code | Color      |
|------|-----------|------|-----------|
| BK   | Black     | WH   | White     |
| RD   | Red       | YL   | Yellow    |
| GR   | Gray      | LG   | Light Gray|
| DG   | Dark Gray | LB   | Light Blue|
| BL   | Blue      | BR   | Brown     |
| MG   | Magenta   | CY   | Cyan      |
| LC   | Light Cyan| LR   | Light Red |
| DF   | Default foreground | DB | Default background |

**Custom color**: `{BBGGRR}` hex — e.g. `{0000FF}` = pure blue, `{9B0000}` = dark red.

**Dual color** (foreground.background): `{0000FF}.{FFFFFF}` or `BK.WH`

## Font style (`fontstyle`)

Single letter or combination: `N` Normal · `B` Bold · `I` Italic · `U` Underlined · `S` Strikeout

## Signal names

Signal names are strings up to 25 characters (e.g. `Q96FG`, `L4T`, `DWATT`).  
Use `setsyn` to create aliases or computed signals.  
Internal signals: `@TIME_SECOND`, `@TIME_MINUTE`, `@TIME_HOUR`, `@TIME_DAY`, `@TIME_MONTH`, `@TIME_YEAR`, `@INIT`, `@SCALECODE`, `@USERNUMBER`

## Comments

Lines starting with `;` are comments and are ignored by the renderer.

```
; This is a comment
xyres 1000 800 {FFFFFF}   ; inline comment after a command
```

## Conditional color

A color parameter can be made conditional on a signal value using `?` syntax:

```
SIGNAL?color_if_true|color_if_false
```

Works anywhere an `anim_color` is expected — named colors, hex, or synonyms on either side.

```
; Button is cyan when W_SHOW=0 (value mode), black background when W_SHOW=1
bitbtn +60 +0  W_SHOW?BK|YL  40 15 "value"  W_SHOW = 0  "" ! "arial" 8 N

; Custom hex colors
bitbtn +100 +0  TESTIT?{00FFDA}|{000000}  60 20 "Higher"  V_INC = 10  "" ! "Arial" 8 B L
```

---

## Conditional blocks

AnimView supports `if/then/begin/end` for conditional rendering. Both uppercase and lowercase are accepted.

```
if "condition" then
begin
  ; commands rendered only if condition is true
end
else
begin
  ; commands rendered if condition is false
end
```

**Condition forms:**

| Form | Meaning |
|------|---------|
| `if "SIGNAME" then` | True if signal/setsyn is non-zero |
| `if "IN_PARAM_03" then` | True if parameter value is truthy |
| `IF "W_SHOW=0" THEN` | Equality check |
| `IF "V_INC>0" THEN` | Greater-than check |
| `IF "(W_SHOW_BMP)" THEN` | Expression result is truthy |

Supported comparison operators: `=`  `>`  `<`  `>=`  `<=`  `==`

Nesting is supported. `begin`/`end` are mandatory even for single commands.

```
if "TMP_FORCED" then
begin
  IF "W_SHOW=0" THEN
  BEGIN
    TEXTBOX +5 -2 +10 -10 C 5 "F" BK YL BK "Arial" 7 B
    SETXY   -5 +2
  END
end
```

### Dynamic variable update pattern

You can update a `setsyn` variable at runtime by redefining it inside an `IF` block. This enables simple stateful counters and accumulators:

```
; V_COUNTER counts up when V_INC > 0, down when V_DEC > 0
IF "V_INC>0" THEN
begin
  SETSYN V_COUNTER "(V_COUNTER+V_INC)"
  SETSYN V_INC     "(0)"               ; clear the trigger
end
IF "V_DEC>0" THEN
begin
  SETSYN V_COUNTER "(V_COUNTER-V_DEC)"
  SETSYN V_DEC     "(0)"
end

VN +0 -20 {FF0000}.{C6C6C6} V_COUNTER "ARIAL" 10 N I

; Buttons that increment/decrement
bitbtn +0  -40  TESTIT?{00FFDA}|{000000}  60 20 "Lower"  V_DEC = 10  "" ! "Arial" 8 B L
bitbtn +100 +0  TESTIT?{000000}|{00FFDA}  60 20 "Higher" V_INC = 10  "" ! "Arial" 8 B L
```

## Global display flags

Use `setsyn` at the top of the page (or in `w_definitions`) to set named flags that widgets can test with `IF "FLAG=value" THEN`. This is the standard way to implement display modes.

```
; in the page header or w_definitions:
SETSYN W_SHOW       "(0)"    ; 0 = show value, 1 = show signal name
SETSYN W_SHOW_GRID  "(0)"    ; 0 = hide grid overlay

; in a widget:
IF "W_SHOW=0" THEN
BEGIN
  vn +0 +0 WT.Wz TMP_VAL "arial" 8 N I[1]
END
ELSE
BEGIN
  nn +0 +0 WT.wz IN_PARAM_01 "arial" 7 N I[1]
END
```

## Signal info box (`signalinfo`)

Append `I` to enable a clickable info popup. Two forms:

- **`I`** — uses signal's own metadata from the database
- **`I[1]`** — shorthand index reference (most common in practice)
- **`I[01=SignalName 02=LongName 03=Bus ...]`** — full inline definition, end with `]`

```
vn +0 +0 WH Q96FG "Arial" 12 B I[1]
```

---

## Quick command reference

For the complete parameter list and all commands, read `references/commands.md`.  
Below are the most frequently used commands.

### Page setup

```
xyres <width> <height> <bg_color> <bitmap> [<panel_opt>] [<window_style>] [<x>] [<y>]
```
Always the first command. Sets canvas size, background color/bitmap.  
`panel_opt`: `"FULLSCREEN"` · `"NOPANEL"`  
`window_style`: `"POPUP"`

```
animcaption "Window Title"
setupdaterate 4          # refresh rate in ticks
setxy 100 200            # move drawing origin
usepixelres              # use pixel resolution (no params)
```

### Static drawing

```
line  x y color x2 y2
box   x1 y1 color x2 y2       # hollow rectangle
sbox  x y  color x1 y1        # solid filled rectangle
cir   x1 y1 color r            # hollow circle
scir  x y  color radius        # solid filled circle
arc   x1 y1 x2 y2 x3 y3 x4 y4 color
pie   x1 y1 x2 y2 x3 y3 x4 y4 color
polygon <n_points> bordercolor fillcolor x1 y1 x2 y2 ... xn yn
pipe  <pipetype> x y color length height <side_border:0/1> <end_border:0/1> [angle]
trapez <trapeztype> x y color length h1 h2 <side_border:0/1> <end_border:0/1>
```

**pipetype**: `1`=horizontal · `2`=vertical · `3`=elbow right-up · `4`=elbow right-down · `5`=elbow left-down · `6`=elbow left-up · `7`=angled  
**trapeztype**: `1`=horizontal · `2`=vertical

Pen control:
```
cset {BBGGRR}                         # set pen color
setpen <width> <style> <mode>         # e.g. setpen 2 solid copy
```

### Static text

```
text    x y angle color "text" fonttype fontsize fontstyle
txn     x y color "text" fonttype fontsize fontstyle
tx1     x y color "text"          # default font, style 1
tx2     x y color "text"          # default font, style 2
textbox x y width height <L/C/R> tab "text" textcolor bgcolor framecolor fonttype fontsize fontstyle
```

### Live signal display (value widgets)

These display a signal's current value. `v1`/`v2` use preset fonts; `vn` lets you choose.

```
v1  x y color signalname [signalinfo]
v2  x y color signalname [signalinfo]
vn  x y color signalname fonttype fontsize fontstyle [signalinfo]
```

Horizontal variants (value + unit side by side):
```
hpt1 x y color signalname [signalinfo]    # value, preset font 1
hpt2 x y color signalname [signalinfo]    # value, preset font 2
hptn x y signalname delta_x_val delta_x_unit sigcolor valcolor unitcolor fonttype fontsize fontstyle [signalinfo]

hve1 x y color signalname [signalinfo]    # engineering unit, font 1
hve2 x y color signalname [signalinfo]    # engineering unit, font 2
hven x y signalname delta_x_unit valcolor unitcolor fonttype fontsize fontstyle [signalinfo]
```

Accumulated 32-bit values (MSW + LSW pair):
```
fx1 x y color signame_MSW signame_LSW multiplier decimals
fx2 x y color signame_MSW signame_LSW multiplier decimals
```

### Signal metadata display

```
e1  x y color signalname    # engineering unit label
e2  x y color signalname
n1  x y color signalname    # signal name label
n2  x y color signalname
nn  x y color signalname fonttype fontsize fontstyle
ln1 x y color signalname    # long name label
ln2 x y color signalname
```

### Logic text (shows different text for true/false)

```
txl1 x y color logic_signal "true text" "false text"
txl2 x y color logic_signal "true text" "false text"
txln x y color logic_signal "true text" "false text" fonttype fontsize fontstyle
```

### Buttons and actions

```
# Action button — shows when signal matches state
bitbtn x y font_color btn_w btn_h "caption" signalname = signalstate "picture.bmp" btntype fonttype fontsize fontstyle pic_location edit_location visible

# Analog/set command button
cmd1 x y char_count rows btntype set_signal = set_value state_signal state_val "row1" "row2"

# Force signal value button
fbutton x y color w h <F/U/A> <0/1> signalname

# Click-action region (rectangle or polygon)
cact <R/P> "x1,y1,x2,y2,..." close_after_action action_type executable cmdline default_dir

# Execute external file button
executefile x y color w h "caption" "executable" "params" fonttype fontsize fontstyle
```

**btntype**: `?`=execute required · `!`=no execute required · `#`=analog · `^`=click-and-hold

### Filled bar (progress/level indicator)

```
fbox x y w h signalname scale_0pct scale_100pct bar_start_color bar_end_color bg_color <H/V> show_bg_bar show_vg_bar [signalinfo]
```

### Embedded widgets

```
# Trend/historian chart
chart x y x1 y1 "chartfile.tee" <TREND/STATIC/HISTORIAN> "from_time" "to_time" <ADD/FIFO> [window_width]

# Popup sub-page (inline hotspot)
hot x y x2 y2 animfilename

# Floating popup window
popup x y width height filename

# Load conditional bitmap
lpic x y w h stretch signal = vis_true_value "file.bmp" transparent t_color_px t_color_py enableback reload_pic

# Event/alarm table
createeventviewer xpos ypos rows <PROCESS/DIAGNOSTIC> "bus_list" ack_mask hide_mask scale_factor
```

### Navigation

```
pgdn filename    # page down link
pgup filename    # page up link
setlinkbutton button filename [xpos] [ypos] [center] "hint" closemyself
```

### Signal configuration (typically near top of file)

```
; Full setsyn syntax:
; SETSYN name expression [met_gain met_off "met_unit" met_dec eng_gain eng_off "eng_unit" eng_dec "longname" "signaltype"]

; Simple alias
SETSYN  tempvar  TTXM

; Constant / global flag
SETSYN  W_SHOW   "(0)"   1.0 0.0 "LOGIC" 0 1.0 0.0 "LOGIC" 0 "display mode" "LOGIC"
SETSYN  W_VAL0   "(0)"   1.0 0.0 "CNT"   0 1.0 0.0 "CNT"   0 "always zero"  "SIGN16"

; Computed / expression
SETSYN  CALCTTXM  "( TTXM * 2 )"  1138 -18 "deg C" 1 2048 0 "deg F" 1 "double TTXM"
SETSYN  flashsig  "( not flashsig )"
SETSYN  TMP_VAL   "( IN_PARAM_01 AND 1 )"  1 0 "LOGIC" 0 1 0 "LOGIC" 0   ; bitmask bit 0
SETSYN  TMP_FORCED "( IN_PARAM_01 AND 2 )"                                 ; bitmask bit 1

; Supported signaltypes: LOGIC  SIGN16  SINGLE  (and others)
; Supported operators in expressions: AND  OR  NOT  +  -  *  /
; Expressions must be wrapped in outer parens: "( expr )"

; Color synonym (map a 2-char code to a display color)
SETCSYN synonym display_color printer_color
; Dynamic color synonym (maps signal range to a color gradient)
SETDYNCSYN synonym start_color end_color printer_color start_val end_val signalname
```

### Timestamps and unit info

```
systimestamp  x y color
unittimestamp x y color
unitname      x y color fonttype fontsize fontstyle
unitnumber    x y color fonttype fontsize fontstyle
```

### Include (reusable sub-page)

```
incl filename ( IN_PARAM_01 IN_PARAM_02 ... )
incl filename                                   ; no parameters
```

**Parameter forms:**

| Form | Meaning |
|------|---------|
| `SIGNAME` | Signal name — passed unquoted |
| `"§Label text"` | Literal text string — `§` prefix marks it as text, not a signal |
| `(0)` / `(1)` / `(2)` | Literal integer/type code — parentheses distinguish it from a signal name |
| `IN_PARAM_01` | Pass-through — forward a received parameter into a nested widget |
| `"§\n+/-?"` | Multiline text — actual newline inside the quoted string for multi-row labels |

```
; No parameters — shared config/definitions file
incl w_definitions

; Signal + type code + boolean flag
incl w_value ( REG1_SP_VAL (1) (0) )

; Nested pass-through: widget forwarding its own params to a child widget
incl w_value_color ( IN_PARAM_01 IN_PARAM_02 )

; Text labels with embedded newline (renders on two lines)
incl w_math_c2i ( "§\n+" "§\n-" )
```

---

## Reusable widgets with `incl`

In any AnimView project, widget files (`.a` files) already live in the **same directory** as the page file being written. Before writing any new page, **always discover what widgets are available** by listing the `.a` files in the project folder, then read the header comments of the ones you plan to use to understand their parameter contracts.

**Workflow:**
1. List all `.a` files in the project directory to see what widgets exist
2. Read the first ~20 lines of any widget you plan to use (the header documents its parameters)
3. Write the page using `incl` with those existing widgets — never recreate inline what a widget already provides

The skill's `references/widgets/` folder contains template examples only, for when no project exists yet. The project's own widget library is always the authoritative source.

### How it works

**Widget file** (`w_value.a`) — uses `IN_PARAM_*` as placeholders, all coords relative:
```
; w_value.a
; IN_PARAM_01 = Signalname
; IN_PARAM_02 = signaltype  (0)=analog (1)=logic (2)=constant
; IN_PARAM_03 = TRUE if forceable logics

incl w_value_color ( IN_PARAM_01 IN_PARAM_02 )  ; nested widget, pass params through

box   +0  +7   WR  +39  -15
sbox  +1  -1   WZ  +37  -13

if "IN_PARAM_03" then
begin
  setsyn TMP_VAL    "( IN_PARAM_01 AND 1 )"  1 0 "LOGIC" 0 1 0 "LOGIC" 0
  setsyn TMP_FORCED "( IN_PARAM_01 AND 2 )"
end
else
begin
  setsyn TMP_VAL    IN_PARAM_01
  setsyn TMP_FORCED "( 0 )"
end

IF "W_SHOW=0" THEN
BEGIN
  setxy  +1  +0
  vn     +0  +0  WT.Wz  TMP_VAL  "arial"  8  N  I[1]
  setxy  -1  +0
END
ELSE
BEGIN
  setxy  -20  -1
  nn     +0   +0  WT.wz  IN_PARAM_01  "arial"  7  N  I[1]
  setxy  +20  +1
END

setxy +39 -6
```

**Parent page** — positions with `setxy`, then calls `incl`:
```
setxy 40 230
incl w_value ( REG1_SP_VAL (1) (0) )
line  +0 +0  WW  +30 +0          ; wire to next element
setxy +30 +0
incl w_value ( REG1_SP_REF (1) (0) )
```

### Passing parameters

| Form | Usage |
|------|-------|
| `SIGNAME` | Signal name, unquoted |
| `(0)` `(1)` `(2)` | Literal integer / type code — parens distinguish from signal name |
| `"§Label text"` | Literal text — `§` prefix marks it as text, not a signal |
| `IN_PARAM_01` | Pass-through — forward a received param into a nested widget |
| `"§\n+/-?"` | Multiline label — actual newline in the string for two-line captions |

Parameters map positionally: first arg → `IN_PARAM_01`, second → `IN_PARAM_02`, etc.

### The `w_definitions` pattern

`w_definitions.a` is always included first in every page (no parameters). It defines the full color synonym table and global signal defaults that all widgets depend on. Never hardcode colors — use the synonyms from `w_definitions`.

**Color synonyms (from the real `w_definitions.a`):**

| Synonym | Color (BGR hex) | Semantic meaning |
|---------|----------------|-----------------|
| `W0` | `{AAFFFF}` | Signal value = 0 (cyan) |
| `W1` | `{AAFFAA}` | Signal value = 1 (green) |
| `W2` | `{CCCCCC}` | Signal value = 2 (gray) |
| `W3` | `{FFFFAA}` | Signal value = 3 (yellow) |
| `W4` | `{FFAAFF}` | Signal value = 4 (purple) |
| `W5` | `{66AAFF}` | Signal value = 5 (blue) |
| `W6` | `{FFE5FF}` | Signal value = 6 (pink) |
| `WT` | `{000000}` | Text (black) |
| `WB` | `{EEEEEE}` | Function block background |
| `WC` | `{AAFFFF}` | Constant background |
| `WV` | `{AAFFAA}` | Value background |
| `WF` | `{CCCCCC}` | Fixed value background |
| `WM` | `{FFFFAA}` | Min/max background |
| `WR` | `{666666}` | Rectangle border around value |
| `WW` | `{333333}` | Wire |
| `WA` | `{333333}` | Arrow |
| `WD` | `{333333}` | Dot (junction) |
| `WS` | `{AA9966}` | Shadow |
| `WO` | `{FFBB88}` | Outer grid |
| `WG` | `{FFDDCC}` | Main grid |
| `WH` | `{FFEEDD}` | Help grid |
| `WZ` | `{000000}` | Temporary / scratch color |
| `BD` | `{999999}` | Block disabled |
| `BO` | `{00FFDA}` | Button feedback on |
| `BF` | `{000000}` | Button feedback off |

**Global signal synonyms (also from `w_definitions.a`):**

```
SETSYN  W_VAL0  "(0)"   ; constant 0 — use as a "false" / zero signal
SETSYN  W_VAL1  "(1)"   ; constant 1 — use as a "true" / one signal
SETSYN  W_SHOW  "(0)"   ; display mode: 0=show value, 1=show signal name
SETSYN  W_CONS  "(1)"   ; show connector info
SETSYN  INIT_HLP  @INIT ; true during AnimView initialisation
```

Page header pattern:
```
incl w_definitions               ; always first — loads all synonyms and globals
SETSYN W_SHOW "(0)"              ; override display mode for this page if needed
```

### Widget design rules

1. **Use only relative coordinates** (`+x +y`) inside widget files — the parent calls `setxy` first, so the widget renders at that anchor.
2. **Comment the parameter contract** at the top of every widget file.
3. **Widgets can nest**: a widget may `incl` another widget, passing `IN_PARAM_*` straight through.
4. **Use `setsyn TMP_*`** inside widgets for intermediate computed values — name them with a `TMP_` prefix to signal they are transient.
5. **Use `IF "FLAG=value" THEN`** to make widgets respond to global display flags set by the page.
6. **Keep widgets single-purpose** — one widget per equipment/block type.

### Widget catalog

Before writing any page, read **`references/widget-catalog.md`** — it lists every known widget with its exact call signature, grouped by category (arrows, wires, value tiles, math blocks, integrators, clamps, switches, transfer functions, etc.). This is the fastest way to find the right widget and its parameters without reading each `.a` file individually.

### Finding available widgets

Always start by listing the project directory for `.a` files:

```
ls *.a
```

Common widget naming conventions in AnimView projects:

| Pattern | Typical purpose |
|---------|----------------|
| `w_value.a` | Signal value display tile |
| `w_definitions.a` | Shared color synonyms and global flags (no params) |
| `w_gain.a` | Gain block |
| `w_clmp.a` | Clamp/limiter block |
| `w_switch.a` | Switch/selector block |
| `w_integrator*.a` | Integrator block variants |
| `w_math_*.a` | Math operation blocks |
| `w_wire_*.a` | Wire routing helpers (up, down, left, right) |
| `w_arrow_*.a` | Directional arrow connectors |
| `w_grid.a` | Background grid overlay (no params) |

Read the header comment block of each widget you need before using it — the parameter contract is always documented there.

### Bundled reference examples

`references/widgets/` in this skill contains:
- `w_value.a` and `avr_pi_reg1.a` — real project files showing correct syntax and patterns
- `value_display.a`, `signal_box.a`, `valve_status.a`, `pump_status.a` — template starters

Use these only when creating a new project from scratch with no existing widgets.

---

## Common patterns

### Display a live signal with label above
```
setxy 200 150
txn  +0 -15 BK "Exhaust Temp" "Arial" 8 N
vn   +0  +0 WH Q96FG "Arial" 12 B I
e1   +50  +0 DG Q96FG
```

### Horizontal pipe with flow direction
```
pipe 1 100 200 {9B0000} 200 12 1 0
```

### Boolean button that shows when signal is ON
```
bitbtn 300 100 BK 80 30 "Running" L4RUN = 1 "" ! "Arial" 8 B L B T
```

### Progress bar (horizontal, 0–100%)
```
fbox 100 200 150 20 FSG 0 25600 {00AA00} {00FF00} {333333} H LTRUE LTRUE
```

### Conditional image
```
lpic 400 200 60 60 0 L28FD = 1 "c_red.bmp" 1 1 1 0 0
```

---

## Typical page structure

```
; === Header ===
xyres 550 300 {FFFFFF}
animcaption "My Page"
usepixelres
setupdaterate 100

incl w_definitions              ; shared colors + global flags — always first
incl signalmap                  ; dummy tag → real signal mapping — always second
SETSYN W_SHOW_GRID "(0)"        ; override any flag for this page if needed

; === Optional background / grid ===
incl w_grid

; === Content — anchor with setxy, then use incl + line for wiring ===
setxy 40 230
incl w_value ( REG1_SP_VAL (1) (0) )
line  +0 +0  WW  +30 +0
setxy +30 +0
incl w_gain ( REG1_PI_KP (0) )
line  +0 +0  WW  +20 +0
setxy +20 +0
incl w_clmp ( REG1_PI_HLM REG1_PI_LLM (0) (0) )

; === Panel buttons ===
addpanelbutton 40 HELP "Documentation" RD.{CCCCCC} "" FALSE 100 "notepad.exe" "path\to\doc"
```

See `references/widgets/avr_pi_reg1.a` for a complete real-world page, and `references/widgets/w_value.a` for a complete real-world widget.

---

## Tips for the coding agent

- **Before writing anything**: list `*.a` files in the project folder and read the headers of widgets you plan to use.
- **Use meaningful dummy tags for all signal names** (e.g. `EXHAUST_TEMP`, `SPEED_REF`) — never use raw control-system signal names directly in the page. Map them in `signalmap.a`.
- Always start with `xyres`, then `incl w_definitions`, then `incl signalmap` — in that order.
- Use `setxy` to anchor each block, then `+x +y` relative coords within it — the entire block moves by changing just the `setxy`.
- **Never recreate inline what a widget already does** — if a `.a` file exists for that block type, use `incl`.
- Widgets are composable: a widget can `incl` another widget, passing `IN_PARAM_*` straight through.
- Comments use `;` — label signal paths and section boundaries.
- Color notation is BGR hex: `{0000FF}` = blue, `{FF0000}` = red. Color synonyms like `WW`, `WR`, `WZ` are defined in `w_definitions.a`.
- Signal names unquoted; text literals quoted with `§` prefix: `"§My Label"`.
- `(0)` / `(1)` / `(2)` in `incl` calls are literal integer params, not signal names.
- Use `setsyn TMP_*` for intermediate computed values inside widgets.
- Use `IF "FLAG=value" THEN BEGIN ... END` to make widgets respond to global display modes.
- `setsyn` lines must appear before any widget that references the alias.
- For all command parameters, see `references/commands.md`.
- For syntax examples and widget templates, see `references/widgets/`.
