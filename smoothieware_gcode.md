# G Code

[G90](https://smoothieware.org/G90)
> G90 means “all moves starting now are in absolute coordinates”.

[G28](https://smoothieware.org/G28)
> On a Reprap, the G28 Gcode means “go to the endstops and stop moving when you have hit them”.
> On a CNC mill ( traditionally ), the G28 G-code means “go to the recorded origin point for the machine”.
> In the Smoothie firmware, if you set Grbl_mode to True (and/or have the cnc build), it will have the “CNC mill” meaning, and if you set it to False ( or do not set it at all ), it will have the Reprap meaning. See [grbl-mode](https://smoothieware.org/grbl-mode).

[G1](https://smoothieware.org/G1)
> G1 means “move while activating the tool”.
> G1's evil twin is [G0](https://smoothieware.org/g0), which means “move while not activating the tool”.

[G21](https://smoothieware.org/G21)
> all moves starting now have their units specified in millimeters ( metric units ).

[G90](https://smoothieware.org/G90)
> all moves starting now are in absolute coordinates.

[G92](https://smoothieware.org/G92)
> set an offset for all coordinate systems

# M Code

https://smoothieware.org/supported-g-codes

M280
> Move servo to S<position> where position is 0-100

M104
> Set Extruder Temperature - S<temperature>

M109
> Set Extruder Temperature and Wait - S<temperature>

M42
> For custom hardware not officially supported in Marlin, you can often just connect up an unused pin and use [M42](https://marlinfw.org/docs/gcode/M042.html) to control it.
> M42 switches a general purpose I/O pin. https://reprap.org/wiki/G-code#M42:_Switch_I.2FO_pin

M82
> Set absolute mode for extruder only

M107
> Turn fan OFF

M207
> Set retract length Smm Fmm/min Zzlift/hop Qfeedrate mm/min

# M Code missing https://smoothieware.org/supported-g-codes

https://reprap.org/wiki/G-code

M202
> Set max travel acceleration

M201
> Set max acceleration

M106
> Turn fan ON
