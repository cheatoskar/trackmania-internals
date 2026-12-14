# Wall climb: one front wheel drives up a vertical wall

Back to the [catalogue](README.md). Related: [wheel ground test](wheel-ground-test.md) (the same missing check behind uber and nosebug), [rammstein](rammstein.md) (same wheel test, the other side of it), [model6.md](../model6.md#contact-handling).

Status: verified (decompile read and re-checked, or reproduced in simulation on a replay that the simulation reproduces exactly), inferred, unverified. Tags: [decompile] (TMNF build key `4d431494`, VAs), [sim].

## The rule [decompile]

1. `CSceneVehicleCar::AbsorbContact` 0x7c3410 hands **every** contact that hits a wheel's surface tree to `WheelAbsorbContact`, whatever the normal. Its test `normal y > 0.2` only picks the impact accumulator (wheel impact `car+0x670` front / `+0x674` rear, else body impact `+0x678`). It does not decide whether the wheel stands on the surface.
2. `CSceneVehicleCar::WheelAbsorbContact` 0x7c11d0 sets the wheel's ground flag (`wheel+0x124`) when `|n.x| < sin 45 deg` (n = contact normal in car space). n.y and n.z are not tested. A face in front of the wheel (normal pointing backwards in car space) counts as ground at any steepness, also when it overhangs (n.y < 0).
3. With one wheel on the ground the Model6 force model runs as on a road. What that means on a face in front of the wheel (ForeverValidator `ApplyModel6ContactWheel`, `WheelAddForceToVehicle`, `ApplyFollowAbsorbReplacement`, `GetSlopeAdherence`; verified [decompile] by reading, effect measured below):
   - The wheel's grip axis is built as `(n.y, -n.x, 0)` from the averaged contact normal, normalised; n.z is ignored. For a face in front (n mostly -z) this axis comes from the two small components and can point mostly along the car's **y** axis, so the "side" grip (side-friction curve times the surface grip) damps the car's speed along its own up axis, i.e. holds it on the wall.
   - The suspension force always acts along the car's +y axis, not along the contact normal. The upward (car y) part of the wall's push-out goes into the damper (up to its stroke), so pressing into the wall compresses the spring and lifts the car along its own up axis.
   - Engine force acts along the car's z axis whenever any wheel counts as ground. Grip and engine are scaled by the car's tilt against gravity (`|g.y|/|g|` in car space: full above 0.7, zero below 0.3 for grip and 0.4 for drive), not by the face the wheel touches, so a car that stays roughly level keeps full grip and drive while one wheel is on a vertical wall.

## Example [sim]

A TMInterface TAS of the campaign map A07-Race (19.39 s). The simulation reproduces it exactly (388 of 388 states, maximum deviation 0).

| race time | what | km/h | height |
|---|---|---|---|
| 12.9-13.0 s | on the road beside a vertical wall, gas + brake + full left steer | 297 to 291 | 64.0 m |
| 13.05 s | slides sideways into the wall; only the front-left wheel touches it | 165 | 64.1 m |
| 13.05-14.25 s | front-left wheel on the wall, other wheels touch the road now and then, gas + brake | 160 to 121 | 64.1-64.5 m |
| **14.26-16.55 s** | **only the front-left wheel touches anything** (no body contact), gas only; the car drives diagonally up the wall at up to 12 m/s vertical speed | 121 to 87 | **64.3 to 80.7 m** |
| 16.6 s | the wheel leaves the top of the wall; the car lands on the next level at about 17.4 s | | |

Wall normal in car space during the climb (280 ticks with only the front-left wheel in contact): `|n.x|` 0.38-0.695, `n.y` -0.28 to 0.88. `|n.x|` stays just below 0.707 the whole time.

Forces [sim]: in the 348 force calls of the climb (race time 14.2-16.6 s) where only the front-left wheel touches, the car's own force accumulator averages (-4.8, **+31.3**, +10.0) m/s^2 in car space: about 3 g along the car's up axis (suspension plus grip on the wall) and the engine's roughly 10 m/s^2 forward. verified [sim]. The wheel's normal stays within `|n.x|` 0.43-0.69, n.y -0.28 to +0.88, n.z -0.89 to -0.06. My reading of the geometry: the car is yawed about 45 deg to the wall and pitched up, so the forward force plus the force along the car's up axis push it along and up the wall. inferred.

Energy: 121 to 87 km/h frees 272 J/kg; 16.4 m of height cost 161 J/kg at g = 9.81. The speed loss alone pays for the height, so there is no kick. The bug is that the wall holds the car like a road. Verified [sim]; the energy split is my arithmetic.

## Open

| question | status |
|---|---|
| minimum speed and the yaw window at a given wall | unverified |
| does the wall hold the car without gas (grip only)? | unverified |
| ceilings: the test ignores n.y, so a wheel touching a ceiling counts as ground. This climb needs it: with ground contact from above switched off (mode 3 of my experiment switch) the car stays at 64.3 m instead of 81.1 m. Details and the other bugs that share the rule: [wheel ground test](wheel-ground-test.md); candidate C13 in [candidates](../candidates.md) | verified [sim] for this climb; use elsewhere unverified |
| a climb on another wheel uses the stale surface of the front-left wheel for engine and grip ([wheel-0 surface bug](README.md)) | inferred |
| is this related to the community "spider bug"? The Miraheze list describes it as freewheel + brake + both steer keys + horn giving huge grip, a different recipe | unverified |
