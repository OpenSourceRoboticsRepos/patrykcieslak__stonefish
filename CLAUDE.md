# CLAUDE.md

## What this is

Stonefish 1.6 (Grimaldi, Cieślak et al., "Stonefish: Supporting Machine Learning Research in Marine Robotics",
ICRA 2025, arXiv 2502.11887): C++17 simulator library for marine robotics. Bullet Physics (in the source tree, double
precision) with geometry based hydrodynamics, and an own OpenGL 4.3 renderer (atmosphere, ocean, sonars, cameras).
The paper adds an event camera, a thermal camera, optical flow and segmentation cameras, thruster models, tethers and an optical modem.
ROS interfaces are in other repositories (`stonefish_ros`, `stonefish_ros2`).

## Layout

- `Library/include`, `Library/src` - `core/` (apps, `SimulationManager`, XML `ScenarioParser`), `entities/`, `actuators/`,
  `sensors/`, `comms/`, `graphics/`.
- `Library/shaders/` - GLSL, installed to `share/Stonefish/shaders` and read at run time. The new cameras are computed here:
  `event.comp`, `opticalFlow.frag`, `materialT*.frag`, `atmSkySunTemp.frag`, `segmentation.frag`.
- `3rdparty/` - Bullet and others. `docs/` - Sphinx documentation.
- `Tests/` - example programs with windows, not unit tests (`-DBUILD_TESTS=ON`). `Tests/CameraTest` has the scenes of
  Fig. 4 to 6 of the paper; the boat of Fig. 5 needs `TEST_THERMAL_CAMERA`.

Conventions: world frame NED (z down); cameras look along their +z axis, x right, y down. `ConsoleSimulationApp` runs without
graphics and without vision sensors, `GraphicalSimulationApp` needs OpenGL 4.3.

## Build / run (upstream)

```bash
sudo apt install libglm-dev libsdl2-dev libfreetype6-dev
cmake -B build && cmake --build build && sudo cmake --install build
cmake -B build -DBUILD_TESTS=ON && cmake --build build   # Tests/CameraTest etc.
```

## Docker (replication)

- `Dockerfile` (`ubuntu:24.04`): installs the library as in the README, Mesa llvmpipe, Xvfb, and the demo programs.
- `docker/patches/` - `01-quadratic-drag.patch` (the "quadratic" drag grows with the third power of the speed) and
  `02-water-surface-mesa.patch` (the shaders of the water surface do not link in Mesa). None is applied by default (`FIXES=0`);
  `--build-arg FIXES=1` applies these two in the image, `FIXES=2` also the four `extra-*.patch` (see below).
- `docker/demo/physics_checks.cpp` - thrusters (5 rotor x 5 thrust models), falling, floating and drifting bodies, modems, tether.
- `docker/demo/sensor_checks.cpp` - rendering in lock step with physics: ideal scene, thermal scene, sonar targets, and the
  authors' `CameraTest` scenes.
- `docker/demo/evaluate.py` - own ODE solutions, ray casting, event generation, catenary; checks and probes, last line
  the result. `docker/demo/run_demo.bash` - default CMD.

```bash
docker build -t stonefish .
docker run --rm stonefish                                     # CPU only, about 2 minutes
docker run --rm -v "$PWD/out:/out" -e OUT_DIR=/out stonefish   # keep images and raw data ("out" must be writable for uid 1000)
docker run --rm --gpus all -e NVIDIA_DRIVER_CAPABILITIES=all -e RENDERER=gpu stonefish
```

Expected: 13 of 14 checks (hydrodynamics fails); `FIXES=1`: 14 of 14; `FIXES=2`: 13 of 14 (thermal camera fails). The exit code leaves
out these two checks unless `-e STRICT=1`. With `RENDERER=gpu` on an NVIDIA GPU the thermal check fails, because the sun warms all bodies by 3.7 C there and by only 0.05 C in Mesa.

Known issues of version 1.6 shown by the probes of the demo:
- `clamp(x, 1.0, 0.001)` in `materialT.frag` and `materialTUv.frag` has its limits swapped, which GLSL leaves undefined: the
  albedo has no effect, and Mesa and NVIDIA give different temperatures. `extra-thermal-albedo.patch` swaps them.
- Event camera: the refractory period is not applied in images after one without events of that pixel (`event.comp`).
- Optical flow: the velocity of a camera mounted away from the centre of a turning body misses omega x r.
- Optical modem: the field of view of the sender is not tested. The water type is ignored in console mode.
- Drag coefficients are weighted with |nx|+|ny|+|nz|, so a sphere has up to 1.73 times more drag along its body diagonal.
- Fluid forces are updated at 50 Hz by default; a light raft then keeps moving up and down. `SetFluidDynamicsPrescaler(1)` helps.
- The process crashes at exit in graphical mode (upstream issue 99, PR 102); the demo leaves with `_Exit`.
