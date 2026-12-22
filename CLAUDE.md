# CLAUDE.md

Isaac Sim 2022.2.1 extension (Python) of "Fast Explicit-Input Assistance for Teleoperation in
Clutter" (IROS 2024, arXiv 2402.02612): grasp and placement suggestions for a teleoperated Franka
Panda, by pointing the gripper (explicit) or by inferring the goal from the trajectory (implicit).

## Architecture

- `srl/teleop/assistance/suggestions.py`: axis-aligned grasp and placement poses per block
- `srl/teleop/assistance/proposals.py`: candidate pattern around the pointing target, pose tables
- `srl/teleop/assistance/check_collision.py`: mesh/mesh collision filter on NVIDIA Warp (CPU or CUDA)
- `srl/teleop/assistance/behavior/scene.py`, `select.py`: scene monitors and choice of the suggestion
- `behavior/control.py`, `behavior/display.py`, `motion_commander.py`: SpaceMouse input, ghosts,
  RMPflow; need Isaac Sim
- `srl/teleop/assistance/tasks/`: study tasks; `srl/teleop/analysis/`: playback of recorded HDF5 files
- No recorded demonstrations, study data or analysis scripts in the repository

## Docker (added for replication, no Isaac Sim)

    docker build -t fast-explicit-teleop:demo .
    docker run --rm -e NVIDIA_VISIBLE_DEVICES=void fast-explicit-teleop:demo    # CPU
    docker run --rm --gpus all fast-explicit-teleop:demo                        # with Fig. 7 on the GPU
    docker run --rm -e NVIDIA_VISIBLE_DEVICES=void fast-explicit-teleop:demo python /opt/demo/centring.py

- `docker/demo/isaac_stubs.py`: stand-ins for `omni.*`, `carb`, `srl.spacemouse`; USD, trimesh and Warp are real
- `docker/demo/world.py`: study blocks (same sizes, seeds, start poses) dropped with MuJoCo; ray cast; box test
- `docker/demo/demo.py`: checks and `[demo] RESULT`; `TELEOP_POSES`, `TELEOP_OUT` are optional
- `docker/demo/centring.py`: effect of the centring line `select.py:576`
