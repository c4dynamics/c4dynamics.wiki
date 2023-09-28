Welcome to the C4dynamics wiki!


# Objects
* For the two main objects of the framework - datapoint class and the rigidbody class - complete the definitions of the variables by adding setters and getters. 
# API's 
...
# Full Integration
C4dynamics shall integrate the last up to date version of the following modules:
## object detection: YOLO

# Systems 
*  
* Add IMU sensor model.
* Seekers: distinguish between optical and electromagnetic seekers (radar). (the distinction should be in terms of the resolution parameter; radar: high range accuracy, optics: high angular accuracy. See also the errors model). 
* Add GPS model. 
* Add laser and lidar models. 
# Algorithms 
* Currently only filters are implemented. There should also be inherent support of: 
** FFT
** Pursuit, guidance, dynamic programming
** Polynomial and Curve Fitting
** Controllers 
# Neural Networks 
* The framework provides the user with objects for developing algorithms for physical systems. Neural networks should have 2 primary purposes in that regard:
** Approximate data samples of an unknown model.
** Provide the option of classifying images as external support and decision-making of the physical system. (Needs more clarification). 
# Features
* Code Optimization (run time)
* Improve plotting options.
* Improve save array options. 
# 6DOF Simulation 
* Implement Runge-Kutta integration.
* Implement angular dynamics equation. 