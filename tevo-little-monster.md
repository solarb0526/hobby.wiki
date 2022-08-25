https://www.facebook.com/groups/TEVO.Monster.Delta.Owners/about

## cura settion

https://www.thingiverse.com/groups/tevo-little-monster-owners-group/forums/general/topic:29679

### Start G-code

```
M280 S10.45
G28
M280 S3.24
G1 Z50 F25000
G30 Z0.5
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