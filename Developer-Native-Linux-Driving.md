> [Developer guides](Developers) · Native Linux port

# Original vehicle physics

Driving is not implemented yet. Whether it is built depends on how quickly the
original-source recovery reaches the level needed to port the vehicle
force/contact integration faithfully. It is not being recreated from scratch.

The song preview is an inspection animation, not a vehicle simulation:

```sh
build/native-linux/reriff --song 'Rolling On' --play
```

## Located original code

The local ILSpy output is `analysis/native-port/decompiled/Module.cs`.
Its source executable SHA-256 is
`2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`.

| Original routine | Source line | Responsibility |
| --- | ---: | --- |
| gaPlayerLocal.calcAutoAccelBrake | 61470 | Pace target to accelerator/brake |
| gaPlayerLocal.tickInput | 61516 | Manual speed offset and controls |
| gaPlayerLocal.tickTargetSpeed | 61767 | Pace correction and smoothing |
| gaVehiclePhys.phys_tickDrive | 143755 | Apply drive impulse |
| gaVehiclePhys.phys_calcLatFriction | 143810 | Surface, drift and boost friction |
| gaVehiclePhys.phys_calcForwardFriction | 143841 | Forward resistance |
| gaVehiclePhys.phys_tickGravityAndBraking | 143866 | Gravity and braking forces |
| gaVehiclePhys.phys_calcSteerAngle | 144454 | Steering state |
| gaVehiclePhys.phys_applySuspAndTyreForces_HI | 144543 | Suspension and tire force/torque |
| gaVehiclePhys.phys_tickInputs | 144897 | Physics input state |
| gaVehiclePhys.phys_spawnWheelRay | 145602 | Wheel collision queries |
| gaVehiclePhys.phys_testWheelRay | 145637 | Wheel contact results |
| gaVehiclePhys.phys_tickGround | 145777 | Ground/air transitions |
| gaVehiclePhys.phys_contactCallback | 146228 | Body contacts |
| gaVehiclePhys.phys_calcGrip | 146350 | Tire grip curve |
| gaVehiclePhys.phys_calcSteer | 146368 | Speed-dependent steering limit |
| gaVehiclePhys.phys_tickAirControl | 146471 | Air control |
| gaVehiclePhys.phys_tickCollision | 146527 | Collision state |
| gaSpring.tick | 238576 | Original spring integrator |

The physics path calls `elPhysBody` and `elPhysWorld` native functions.
The decompilation identifies Bullet world/importer types and declares engine
body functions as external methods (for example `elPhysBody.phys_moveCallback`
at line 318730). Locating the managed force routines alone does not complete
the body/contact integration, which still needs recovery or a validated
integration. Some ILSpy expressions in the tire-force routine also have
unresolved stack types; verify them against IL or disassembly rather than
guessing.

## Retained, independently checked ports

`driving.hpp` contains the steering-limit and signed brake-decision scalar
ports; `gameplay.hpp` retains the recovered gearbox torque curve. The isolated
original-executable reference host supplies 108 steering and 90 brake
evaluations, and native outputs match with zero maximum steering error. These
results establish helper parity only.

```sh
make -C NativeLinux all test
build/native-linux/test-driving analysis/native-port/driving-reference
```

See [port scope, source evidence and tests](Developer-Native-Linux-Physics-recovery)
for the wider physics recovery.
