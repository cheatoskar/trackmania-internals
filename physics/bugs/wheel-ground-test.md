# Wheel ground test: one missing check behind wall climb, uber and nosebug

Back to the [catalogue](README.md). Related: [wall climb](wallclimb.md), [uberbug](uberbug.md), [nosebug](nosebug.md), [rammstein](rammstein.md) (the other side of the same test), [candidates](../candidates.md) (C12, C13).

Status: verified (decompile read and re-checked, or reproduced in simulation on a replay that the simulation reproduces exactly), inferred, unverified. Tags: [decompile] (TMNF build key `4d431494`, VAs), [sim].

## The rule [decompile]

`CSceneVehicleCar::WheelAbsorbContact` 0x7c11d0 (ForeverValidator `scene_vehicle_car_wheels.cpp`) sets a wheel's ground flag per contact with

```
ground = |n.x| < sin 45 deg        n = contact normal in car space
```

n.y and n.z are never tested. A wheel therefore "stands" on any face that is not tilted more than 45 deg sideways: a face **in front of or behind** the wheel (n mostly along z) and a face **above** it (n.y < 0: a ceiling, an overhang, the road under a car on its roof). Once one wheel has the flag, the whole Model6 force model runs: engine force along the car's z axis, side grip, suspension along the car's y axis, the burnout/donut state machine. The donut entry then only checks the touched face in **world** space (`y >= 0.75`), not the car's pose ([nosebug](nosebug.md)). verified [decompile].

## Experiment [sim]

I added an opt-in experiment switch to my ForeverValidator branch and replayed TAS runs that ForeverValidator reproduces exactly (with the switch off all of them still match, maximum deviation 0):

- mode 1: a wheel only stands on faces under it, `n.y > sin 45 deg` in car space (what the rule looks meant to do);
- mode 3: only `n.y > 0` is added (no ground contact from above);
- the mode can be applied only from a tick shortly before the event, so the run is identical up to it. "First change" is the first force call that differs from the original.

| replay | event | mode | first change | result with the mode | original |
|---|---|---|---|---|---|
| A07 TAS 19.39 | wall climb | 1 | tick 15620 (slide into the wall) | max height 64.0 m, no climb | 81.1 m |
| same | | 3 | tick 16800, call 1 (climb start) | max height 64.3 m, no climb | 81.1 m |
| Ka_ky TAS, from tick 8900 | uber at 8910 | 1 | 8910 call 1 (front-left hits the border) | max 390 km/h, no uber | 962 km/h |
| same, from 8900 | | 3 | 8910 call 2 | max 390 km/h, no uber | 962 km/h |
| C02 TAS 30.12, from 28780 | uber at 28790 | 1 | 28780 call 2 | max 285 km/h, car stops later | 1000 km/h |
| same, whole run | | 3 | 28790 call 0 | max 285 km/h, no uber | 1000 km/h |
| riotas noseboost 8.64 | nose ride + noseboost | 1 | 9390 call 4 (front-left on the road, n = (0.00, 0.16, -0.99)) | max 494 km/h, 0 donut calls | 1000 km/h, 33 donut calls |
| same | | 3 | none | unchanged (no contact from above) | |
| CA1EB D-0 6.94 | ramm, nose, noseboost | 1 | 6620 (rise on the front-right wheel) | max 428 km/h, 0 donut calls | 1000 km/h, 101 donut calls |
| same | | 3 | 7860 (nose ride) | max 827 km/h | 1000 km/h |

Hit-wheel normals in car space at the events (averaged per call, from the unmodified runs): Ka_ky front-left (-0.55, 0.22 to 0.36, -0.77), C02 front-right (0.33 to 0.37, 0.03 to 0.24, -0.91 to -0.93), A07 front-left `|n.x|` 0.43-0.69 with n.y -0.28 to +0.88, riotas front-left (0.00, 0.16, -0.99), D-0 front-right (0.53, 0.71, -0.46). verified [sim].

## What it means

- Every big kick in these five TAS runs needs a wheel to count as standing on a face that is not under it. With a "face must be under the wheel" test none of them happens. The wall climb and both ubers even need contacts **from above** (n.y <= 0 for at least one contact of the stack); the noseboost in riotas does not. verified [sim] for these runs.
- The wall climb ([wallclimb](wallclimb.md)), the uber's border hit ([uberbug](uberbug.md)) and the nose position ([nosebug](nosebug.md)) are one rule, not three: only the sideways tilt of the contact normal is tested. inferred from the five runs and the code.
- What the test still does: a face tilted more than 45 deg **sideways** is never ground ([rammstein](rammstein.md)).

## Open

| question | status |
|---|---|
| ground contact from above outside these set-ups: a wheel top touching a ceiling or overhang should give engine force, side grip and suspension for that call ([C13](../candidates.md)) | unverified |
| the order of contacts inside one collision pass also decides the flag ([C12](../candidates.md)) | unverified in game; small effect in simulation |
