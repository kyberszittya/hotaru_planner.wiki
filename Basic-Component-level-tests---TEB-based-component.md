# Basic component-level tests (TEB based local planner)

## Relay test
No obstacle on linear trajectory.

Expected to not switch to replanning state.

Launch with:
```bash
roslaunch hotaru_planner_node_teb test-planner-bare.launch
```

## Simple obstacle test
Obstacle on linear trajectory ahead.

Expected to switch to replanning state.

```bash
roslaunch hotaru_planner_node_teb test-planner-bare_with_obstacle.launch
```

## Interpolated reference trajectory with avoidable obstacle (WIP)
Obstacle on a curved trajectory.

Expected to switch to replanning state.

## Interpolated reference trajectory (WIP)