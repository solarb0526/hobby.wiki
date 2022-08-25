https://www.facebook.com/groups/TEVO.Monster.Delta.Owners/about

## cura settion

https://www.thingiverse.com/groups/tevo-little-monster-owners-group/forums/general/topic:29679

### Start G-code

```
G28 ;Home
G92 E0
M280 PS3
G28 ; home all axes
G1 Z50 F25000 ; lift noizzle
G30 Z0.3; single z-prove
M280 S7 ; Lift BL Sensor
```

### End G-code

```
G92 E0
G1 E-8.0 F9000
M104 S0
M140 S0
G28 ; home x
M84 ; disable motors
```