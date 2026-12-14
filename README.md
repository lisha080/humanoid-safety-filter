# A Safety Filter for Humanoid Policies

This repository holds the code for my Barrett Honors thesis at Arizona State University, "A Safety Filter for Humanoid Policies", written by Lisha Seekal Ramamurthy and directed by Ransalu Senanayake.

The thesis tests a thin quadratic-program filter that sits between a frozen PPO tracking policy and the joints of a simulated Unitree G1. The filter changes only the joint targets, and it makes the smallest change that keeps chosen points on the robot's arm behind a wall in front of the pelvis.

The code is still being added to this repository. It will include the filter, the settings file and command-line tool, a local web page, the tests, the saved results behind the thesis tables and figures, and a few simulation videos.

Everything here covers one policy throwing a punch in simulation.
