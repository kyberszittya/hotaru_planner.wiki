# Using planner with a simulation in Gazebo
You can use any environment you prefer. Keep in mind, that this targets a single component, on networks the topic naming might vary.

## Autoware components
There is an autoware bridge co-developed with this platform. Minimally you will need the following nodes from autoware.ai to see the planner in action:
- ray_ground_filter OR ring_ground_filter
- lidar_euclidean_cluster
- mpc_follower OR pure_pursuit
- waypoint_loader

## Steps to start simulation
Start gazebo server:
```bash
rosrun gazebo_ros gzserver
```
Load Nissan Leaf simulation (or any other car with a __ctrl_cmd__ interface):
```bash
roslaunch nissan_gazebo_sim nissan.leaf.3d.gen.launch
```
Run Nissan Leaf related components (_abs_ if you are localizing in the UTM frame, otherwise in a relative frame _rel_):
```bash
roslaunch hotaru_planner_node_teb hotaru-nissan.leaf.abs.launch
```
Run Autoware __runtime_manager__ and start the minimally required components.

Now run a planner (e.g. TEB-based planner):
```bash
roslaunch hotaru_planner_node_teb hotaru_planner_teb.launch
```
In RViz, visualize the following topics, to see trajectory output:
- input_trajectory_viz (input trajectory of the current node)
- refined_trajectory_viz (output trajectory of the current node)