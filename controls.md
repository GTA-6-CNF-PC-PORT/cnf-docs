# Controls

**F10 → Key bindings.** Click a row, press a key. **Delete** clears, **Reset to default** restores one row.

Raw mouse on by default; `CNF_MOUSE_SENS` overrides sensitivity, `CNF_MOUSE_RAW_BATCH=1` for 4–8 kHz devices, `CNF_HIDE_PAD_CURSOR=1` hides the pointer until motion.

Conflicts are refused with the owning action named. Foot and aircraft binds never collide; F7/F10/F11 stay reserved.

Aircraft, keyboard driving on:

```
AircraftYawLeft = A
AircraftYawRight = D
AircraftPitchForward = Num8
AircraftPitchBack = Num5
AircraftRollLeft = Num4
AircraftRollRight = Num6
AircraftFire = Space
AircraftGear = G
```

`WalkScale` 0.1–1.0, clamped. If `RightStickMouse` sits on `Alt`, use **Right Alt** for the mouse stick.
