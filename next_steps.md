# reBotArm Grasping Integration Plan

## Goal and scope

Add a reBotArm extension under `src/grasping_rebotarm`, following the
`grasping_tms` integration pattern while reusing the existing `grasping` and
`reBotArm` packages. Support both B601 DM and RS models, with MoveIt demo and
hardware modes. Initial implementation and demo checks are complete; hardware
and calibration remain unverified.

Gripper compatibility is assessed below. The RS SRDF now includes a gripper
planning group as requested; gripper controllers and the driver remain
unchanged. Do not claim end-to-end grasping works until a compatible gripper
path is selected and tested separately.

## Current integration points

- `grasping_tm` composes a robot-specific MoveIt launch with
	`grasping_control`'s motion execution, scene manager, and optional feasibility
	service. It supplies robot-specific motion and workspace configuration.
- `rebotarm_moveit_config` already provides `demo.launch.py` and
	`hardware.launch.py`, each selecting DM or RS. Hardware MoveIt expects an
	independently running reBotArm driver; do not start a second driver, state
	publisher, or MoveIt instance accidentally.
- Both reBotArm SRDFs define the `arm` planning group from `base_link` to
	`gripper_tcp`, a `world` virtual frame, and joints `joint1` through `joint6`.
	The existing `gripper_tcp` is a zero-offset frame; its physical TCP and any
	camera or grasp frame transforms require verification and calibration.
- Demo publishes `/joint_states`; the default hardware configuration publishes
	`/rebotarm/joint_states` and remaps MoveIt and robot state publisher to it.
	The grasping nodes must consume the same live arm state as MoveIt. Hardware
	mode currently requires the `rebotarm` namespace because the upstream MoveIt
	controller action name is fixed.

## Gripper assessment (read-only)

- DM and RS MoveIt now both have a `gripper` planning group, named open/closed
	states, and an end-effector declaration. The RS group contains both
	independently planned finger joints; real hardware has one gripper motor, so
	simulation planning does not establish hardware execution compatibility.
- Demo configures and spawns gripper `FollowJointTrajectory` controllers for
	both models. This is simulated controller configuration, not proof of
	hardware gripper execution.
- Hardware MoveIt configures only the arm trajectory controller. The reBotArm
	driver separately exposes `control_msgs/action/GripperCommand` at
	`/<arm_namespace>/gripper/command`, plus gripper services. The grasping
	simple-grasp node expects `GripperCommand`, so the action type matches, but
	matching types alone does not establish interchangeable semantics.
- The driver sends the requested position to the gripper motor in radians.
	Current configured open/close motor positions are DM `-5.0`/`0.0` and RS
	`5.0`/`0.0`; published MoveIt finger joints are scaled separately. These are
	not the TM gripper's meter-valued defaults. Confirm actual limits, effort,
	feedback, cancellation, and stall behavior before connecting a grasp sequence.
- No demo `GripperCommand` server is established by the existing MoveIt demo
	launch. Keep demo arm validation separate from gripper testing. Any bridge or
	hardware grasp integration is a separate decision and is not included here.

## Implementation steps

1. **Create the extension package.** Add a ROS 2 package in
	 `grasping_rebotarm` with dependencies on the existing grasping and reBotArm
	 packages, installed launch/config files, and a concise README. Follow the
	 TM extension's composition rather than copying the upstream MoveIt model.
2. **Configure motion and scenes.** Provide DM/RS-aware motion parameters for
	 planning group `arm`, frame `world`, end link `gripper_tcp`, six actual
	 joint names, MoveIt action and IK service, and the correct demo/hardware
	 joint-state topics. Reuse an empty workspace initially with a valid tool
	 frame; expose workspace and scene parameters. Do not ship unverified TM
	 poses, dimensions, or calibration as reBotArm defaults.
3. **Compose launches.** Expose `model`, demo versus hardware, namespace,
	 RViz, motion config, workspace, and optional feasibility service. Include
	 the corresponding upstream MoveIt launch and `grasping_control` motion
	 launch. Hardware mode should document its separately started driver and
	 propagate namespace and joint-state selection consistently. Preserve the
	 actual upstream `launch_feasiblity_service` spelling where required.
4. **Document operation and safety.** Give build and source commands, DM/RS
	 demo and hardware examples, driver prerequisites, scene activation,
	 motion/feasibility checks, and frame/calibration guidance. Explicitly call
	 out the separate gripper assessment and lack of an end-to-end grasp claim.
	 Hardware instructions must warn that bringup can enable, home, and close
	 the gripper and that execution moves the arm.
5. **Validate in stages.** Add focused configuration and launch tests for both
	 models, demo/hardware selection, namespace/topic propagation, parameter
	 files, and optional feasibility. Build the new package and its dependencies;
	 run tests and launch argument checks. In demo, verify TF and live joint
	 states, scene activation, IK/feasibility, and a conservative arm-only MoveIt
	 motion. Record unavailable dependencies or tests rather than claiming they
	 passed. Hardware validation is a separate, supervised step after reviewing
	 limits and safety; do not launch or move hardware without authorization.

## Acceptance criteria

- DM and RS select their existing MoveIt model and controllers correctly in
	demo and hardware modes, without duplicated driver or TF publishers.
- Scene manager, arm motion actions, and optional feasibility service see the
	intended robot state and frames; planning and execution are checked in demo.
- Configuration, launch tests, build results, and remaining hardware or
	calibration limitations are documented. Apart from the RS SRDF planning
	definitions, no gripper implementation is changed.

## Implementation status

- The `grasping_rebotarm` package composes existing MoveIt and grasping
	launches, supplies empty-scene and arm settings, and bridges sensor-QoS
	hardware joint states to the grasping subscribers. Hardware mode currently
	requires the `rebotarm` namespace because the MoveIt controller is fixed.
- Both demo models passed scene activation, arm planning, and a small mock-arm
	execution; RS Cartesian IK and MoveIt gripper planning also succeeded.
	Hardware-mode scene, joint-state relay, and planning were checked using the RS
	fake driver.
- Real hardware, calibrated scenes and TCPs, and gripper execution remain
	unverified. See `src/grasping_rebotarm/README.md` for commands and safety.

## Teleoperation status

- Optional MoveIt Servo is configured for the DM and RS demo trajectory
	controller, using the existing grasping keyboard node. Servo launch is
	blocked in hardware mode pending a validated command and watchdog path.
- RS demo checks covered keyboard command delivery, timeout stopping, scene
	updates, and collision halt. DM Servo startup and controller wiring were
	checked; DM keyboard motion and all hardware jogging remain unverified.
