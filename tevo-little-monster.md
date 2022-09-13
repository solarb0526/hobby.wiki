https://www.facebook.com/groups/TEVO.Monster.Delta.Owners/about

## cura settion

https://www.thingiverse.com/groups/tevo-little-monster-owners-group/forums/general/topic:29679

### Start G-code

```
M280 S10.45
G28
M280 S3.24
G1 Z50 F25000
G30 Z0.75; bed leveling
M280 S7.36
G1 X0 Y0 Z100
M42
G21
G90
M82
G92 E0
G1 E-5 F3000
G92 E0
G1 Z2 F36000
G1 X-0.018 Y-15.537 F36000
G1 Z0.3 F36000
G1 E5 F3000
G1 F2400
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

```
;FLAVOR:Repetier
;TIME:106049
;MINX:-93.1
;MINY:-93.14
;MINZ:0.3
;MAXX:93.1
;MAXY:93.088
;MAXZ:183
;Generated with Cura_SteamEngine main


M109 S210 ; Set Extruder Temperature and Wait
M82 ;absolute extrusion mode
G28 ; home
M280 S7.36 ; Move servo to S<position> where position is 0-100
G1 X0 Y0 Z100 ; move while activating the tool
M42; switches a general purpose I/O pin
G21 ; all moves starting now have their units specified in millimeters
G90 ; all moves starting now are in absolute coordinates.
M82 ; Set absolute mode for extruder only
G92 E0 ; set an offset for all coordinate systems
G1 E-5 F3000
G92 E0
M106; FAN ON
```

# printing parts

Tevo little monster wire cover
- https://www.thingiverse.com/thing:2214565

https://www.thingiverse.com/thing:3624495
- https://www.thingiverse.com/thing:3624495