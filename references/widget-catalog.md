# AnimView Widget Catalog

All widgets extracted from `w_library.a`. Each entry shows the `incl` call signature
as used in real pages. Parameters follow the positional `IN_PARAM_01, 02, ...` convention.

Read `references/widgets/w_library.a` to see the complete demo page that renders every widget.
Read individual widget `.a` files to see parameter contracts before use.

---

## Arrows / Connectors

| Widget | Call | Description |
|--------|------|-------------|
| `w_arrow_u` | `incl w_arrow_u` | Arrow pointing up |
| `w_arrow_r` | `incl w_arrow_r` | Arrow pointing right |
| `w_arrow_d` | `incl w_arrow_d` | Arrow pointing down |
| `w_arrow_l` | `incl w_arrow_l` | Arrow pointing left |

---

## Wire routing

| Widget | Call | Description |
|--------|------|-------------|
| `w_wire_r` | `incl w_wire_r` | Wire going right |
| `w_wire_l` | `incl w_wire_l` | Wire going left |
| `w_wire_u` | `incl w_wire_u` | Wire going up |
| `w_wire_d` | `incl w_wire_d` | Wire going down |
| `w_wire_b` | `incl w_wire_b` | Wire branch / junction |
| `w_wire_c` | `incl w_wire_c` | Wire corner |

---

## Value display

| Widget | Call | Description |
|--------|------|-------------|
| `w_value` | `incl w_value ( SIGNAL (type) )` | Value tile — responds to W_SHOW flag |
| `w_value2` | `incl w_value2 ( SIGNAL (type) )` | Value tile variant 2 |

**type codes:** `(0)`=analog, `(1)`=logic, `(2)`=constant

```
incl w_value ( EXHAUST_TEMP (1) (0) )   ; logic signal, not forceable
incl w_value ( SPEED_REF    (2) (0) )   ; constant display
```

---

## Grid and display helpers

| Widget | Call | Description |
|--------|------|-------------|
| `w_grid20` | `incl w_grid20` | 200×200 grid cell (anchor=top/left, next=+200+0) |
| `w_cons_a` | `incl w_cons_a` | Connector anchor marker (call before a widget in catalog pages) |
| `w_cons_n` | `incl w_cons_n` | Connector next marker (call after a widget in catalog pages) |

---

## Function blocks — Transfer functions

| Widget | Call | Description |
|--------|------|-------------|
| `w_tfcn` | `incl w_tfcn ( SIGNAL )` | Transfer function, 1 param |
| `w_tfcn2` | `incl w_tfcn2 ( ... )` | Transfer function variant 2 |
| `w_tfcn3` | `incl w_tfcn3 ( S1 S2 )` | Transfer function, 2 params |
| `w_tfcn4` | `incl w_tfcn4 ( S1 S2 S3 )` | Transfer function, 3 params |
| `w_tfcn5` | `incl w_tfcn5 ( "§Row 1" "§Row 2" )` | Transfer function with 2-row text label |
| `w_tfcn_r` | `incl w_tfcn_r ( SIGNAL )` | Transfer function, right-facing |
| `w_tfcn6_r` | `incl w_tfcn6_r` | Transfer function 6, right-facing (no params) |

```
incl w_tfcn ( REG1_PI_TP1 )
incl w_tfcn5 ( "§s + 1" "§s" )          ; renders two-line label
```

---

## Function blocks — Gain

| Widget | Call | Description |
|--------|------|-------------|
| `w_gain` | `incl w_gain ( SIGNAL (type) )` | Gain block (triangle shape) |
| `w_gain_2` | `incl w_gain_2 ( SIGNAL (type) )` | Gain block variant 2 |

```
incl w_gain ( REG1_PI_KP (0) )
```

---

## Function blocks — Clamp / Limiter

| Widget | Call | Description |
|--------|------|-------------|
| `w_clmp` | `incl w_clmp ( MAX_SIG ENABLE (type1) (type2) )` | Clamp / limiter |
| `w_clmp_ext` | `incl w_clmp_ext` | Extended clamp (no params) |
| `w_int_clmp` | `incl w_int_clmp ( MAX_SIG ENABLE (type1) (type2) )` | Integrator with clamp |
| `w_int_x_lvl_clmp` | `incl w_int_x_lvl_clmp ( MAX_SIG ENABLE (type1) (type2) )` | Integrator × level clamp |
| `w_int_lvl_clmp` | `incl w_int_lvl_clmp` | Integrator level clamp (no params) |

```
incl w_clmp ( REG1_PI_HLM REG1_PI_LLM (0) (0) )
```

---

## Function blocks — Integrators

| Widget | Call | Description |
|--------|------|-------------|
| `w_int` | `incl w_int` | Basic integrator |
| `w_int_s` | `incl w_int_s` | Integrator with set input |
| `w_int_r` | `incl w_int_r` | Integrator with reset |
| `w_int_x` | `incl w_int_x` | Integrator × |
| `w_int_x_lvl` | `incl w_int_x_lvl` | Integrator × level |
| `w_integrator` | `incl w_integrator ( S1 S2 S3 S4 (t1) (t2) (t3) )` | Full integrator block |
| `w_integrator_reset` | `incl w_integrator_reset ( S1 S2 S3 S4 (t1) (t2) (t3) )` | Integrator with reset block |

```
incl w_integrator_reset ( REG1_PI_TP1 REG1_PI_KI REG1_PI_HLM REG1_PI_LLM (0) (0) (0) )
```

---

## Function blocks — Switch / Selector

| Widget | Call | Description |
|--------|------|-------------|
| `w_switch` | `incl w_switch ( "§label" SIGNAL )` | Switch with label and controlling signal |
| `w_switch_x4` | `incl w_switch_x4` | 4-input selector switch |
| `w_switch_x5d` | `incl w_switch_x5d ( "(default)" )` | 5-input selector with default value |
| `w_switch_y3` | `incl w_switch_y3 ( (type) )` | 3-output switch |

```
incl w_switch ( "§\n>0" EXLON )
incl w_switch_x5d ( "(6)" )
```

---

## Function blocks — Math operations

Right-input math blocks (inputs come from the right):

| Widget | Call | Description |
|--------|------|-------------|
| `w_math_r1i` | `incl w_math_r1i ( "§op" )` | 1 input, right, with operator label |
| `w_math_r1i_r` | `incl w_math_r1i_r ( "§op" )` | 1 input, right-facing reversed |
| `w_math_r1i_l` | `incl w_math_r1i_l ( "§label" )` | 1 input, right, left-aligned label |
| `w_math_r2i` | `incl w_math_r2i ( ... )` | 2 inputs, right |
| `w_math_r2i_r` | `incl w_math_r2i_r ( "§op1" "§op2" )` | 2 inputs, right-facing reversed |
| `w_math_r3i` | `incl w_math_r3i` | 3 inputs, right |

Center/summing math blocks:

| Widget | Call | Description |
|--------|------|-------------|
| `w_math_c2i` | `incl w_math_c2i ( "§op1" "§op2" )` | 2 inputs, center |
| `w_math_s2i` | `incl w_math_s2i` | 2-input summing block |
| `w_math_s3i` | `incl w_math_s3i` | 3-input summing block |
| `w_math_s4i` | `incl w_math_s4i ( "§+" "§*" "§---" "§/" "§-" )` | 4-input summing (5 op labels) |
| `w_math_s5i` | `incl w_math_s5i ( "§+" "§-" "§*" "§+" "§-" )` | 5-input summing |
| `w_math_s6i` | `incl w_math_s6i ( "§+" "§-" "§*" "§---" "§/" "§+" "§-" )` | 6-input summing |
| `w_math_s7i` | `incl w_math_s7i ( "§+" "§-" "§*" "§+" "§-" "§+" "§-" )` | 7-input summing |

```
incl w_math_c2i ( "§\n+" "§\n-" )       ; +/- summing junction
incl w_math_r2i_r ( "§\n    X" "§\n    " )
```

---

## Function blocks — Other

| Widget | Call | Description |
|--------|------|-------------|
| `w_poe` | `incl w_poe` | Power of e (eˣ) |
| `w_poe_r` | `incl w_poe_r` | Power of e, reversed |
| `w_z-1` | `incl w_z-1` | Unit delay (z⁻¹) |
| `w_z-1_r` | `incl w_z-1_r` | Unit delay, reversed |
| `w_drp` | `incl w_drp` | Positive rising-edge detector |
| `w_inv_r` | `incl w_inv_r` | Inverter, right-facing |
| `w_derivative` | `incl w_derivative ( S1 S2 )` | Derivative block |

---

## Higher-order transfer functions

| Widget | Call | Description |
|--------|------|-------------|
| `w_so_tfcn1` | `incl w_so_tfcn1 ( S1 V0 S2 V0 S3 V0 S4 V0 S5 V0 S6 V0 )` | Second-order TF (6 signal+init pairs) |
| `w_to_tfcn1` | `incl w_to_tfcn1 ( S1 V0 S2 V0 S3 V0 S4 V0 S5 V0 S6 V0 )` | Third-order TF (6 signal+init pairs) |

```
; Use W_VAL0 (always 0) as the init value placeholder
incl w_so_tfcn1 ( MAXIE2 W_VAL0 MAXIE2 W_VAL0 MAXIE2 W_VAL0 MAXIE2 W_VAL0 MAXIE2 W_VAL0 MAXIE2 W_VAL0 )
```

---

## Linear interpolation

| Widget | Call | Description |
|--------|------|-------------|
| `w_lin_int_10` | `incl w_lin_int_10 ( X0 Y0 X1 Y1 ... X9 Y9 )` | 10-point linear interpolation table (20 params) |

```
incl w_lin_int_10 ( SP_X0 SP_Y0  SP_X1 SP_Y1  SP_X2 SP_Y2  SP_X3 SP_Y3  SP_X4 SP_Y4
                    SP_X5 SP_Y5  SP_X6 SP_Y6  SP_X7 SP_Y7  SP_X8 SP_Y8  SP_X9 SP_Y9 )
```

---

## Tap points

| Widget | Call | Description |
|--------|------|-------------|
| `w_tp_u` | `incl w_tp_u ( SIGNAL )` | Tap point above the wire |
| `w_tp_d` | `incl w_tp_d ( SIGNAL )` | Tap point below the wire |

---

## Quick reference: wiring a signal path

```
setxy 40 230
incl w_value ( SP_VAL (1) (0) )       ; input value tile
line  +0 +0  WW  +30 +0               ; wire to next block
setxy +30 +0
incl w_math_c2i ( "§\n+" "§\n-" )     ; summing junction
incl w_wire_d                          ; wire down
line  +0 +0  WW  +60 +0
setxy +60 +0
incl w_gain ( KP_GAIN (0) )            ; gain block
line  +0 +0  WW  +10 +0
setxy +10 +0
incl w_clmp ( HI_LIM LO_LIM (0) (0) ) ; clamp/limiter
line  +0 +0  WW  +30 +0
setxy +30 +0
incl w_arrow_r                         ; output arrow
incl w_value ( OUT_VAL (1) (0) )       ; output value tile
```
