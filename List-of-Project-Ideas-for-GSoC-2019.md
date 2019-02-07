AliceVision provides a fully integrated framework for 3D reconstruction, photomodeling and camera tracking. We aim to provide a strong software basis with state-of-the-art computer vision algorithms that can be tested, analyzed and reused to foster open science. Links between academia and industry is a requirement to provide cutting-edge algorithms with the robustness and the quality required all along the visual effects and shooting process.
This open approach enables both us and other users to achieve a high degree of integration and easy customisation for any 3D Computer Vision pipeline.
Beyond our project objectives, open source is a way of life. We love to exchange ideas, improve ourselves while making improvements for other people and discover new collaboration opportunities to expand everybody’s horizon.

Here is a list of topics we would like to develop with students:
* [Project 1: Meshroom Cloud Rendering](#project-1-meshroom-cloud-rendering)
* [Project 2: Improve Offline Camera Tracking Robustness](#project-2-improve-offline-camera-tracking-robustness)
* [Project 3: IMU Sensor Fusion for Camera Tracking](#project-3-imu-sensor-fusion-for-camera-tracking)
* [Project 4: Depth Map GPU Optimization](#project-4-depth-map-gpu-optimization)


### Project 1: Meshroom Cloud Rendering

* **Required skills**: Python
* **Challenges**: Optimize usage of computation resources
* **Primary mentor**: Sebastian Tatut - Software Engineer at Mikros Image in Paris (France)
* **Secondary mentor**: Fabien Castan - Software Engineer at Mikros Image in Paris (France)

The objective is to be able to launch [Meshroom](https://github.com/alicevision/meshroom) computation on Google Cloud Platform (GCP) to speed up computation of large scenes.
The open source render management system [OpenCue](https://github.com/imageworks/OpenCue) (recently released by Google and Sony Picture Imageworks) will be tested and evaluated. The advantage of this API is that it provides a solution that can work with a renderfarm on premise or in the cloud in a transparent way. The alternative will be to use GCP API directly if more flexibility is needed for resources selection. After a first naive implementation, the objective will be to optimize the computation resources to choose most effective resources for each step of the pipeline.


### Project 2: Improve Offline Camera Tracking Robustness

* **Required skills**: C++, Computer Vision
* **Challenges**: Design and experiment multiple solutions to improve camera tracking robustness in particular regarding motion blur.
* **Primary mentor**: Fabien Castan - Software Engineer at Mikros Image in Paris (France)
* **Secondary mentor**: Simone Gasparini - Assistant Professor at Toulouse INP (France), Visiting Professor at University of Clermont Auvergne (France)

The objective is to provide an open source solution for camera tracking, which is a common prerequisite for all shots requiring digital visual effects for film or advertising.
AliceVision camera tracker is based on a 3D point cloud, from initial 3D Reconstruction of the shooting set, which provides a reference coordinate system for all the shots in the same location. Thanks to this scene representation, it shifts the problem of camera tracking to that of camera localization. This approach delivers a more robust and accurate estimation of the camera pose, without suffering from the well-known problems of sequential camera tracking techniques (tracking failure due to critical movements of the camera, moving objects occlusions, motion blur, etc.). As in all image-based solution, the motion blur and defocus still remains the most important challenge that we would like to tackle in this project.


### Project 3: IMU Sensor Fusion for Camera Tracking

* **Required skills**: C++, Computer Vision
* **Challenges**: Integrate IMU(s) data with image-based localization provided by computer vision techniques
* **Primary mentor**: Simone Gasparini - Assistant Professor at Toulouse INP, Visiting Professor at University of Clermont Auvergne (France)
* **Secondary mentor**: Fabien Castan - Software Engineer at Mikros Image in Paris (France)

The ambition is to integrate [Kalibr](https://github.com/ethz-asl/kalibr) (released under BSD) into the AliceVision framework to provide a complete camera tracking solution that can calibrate any IMU (Inertial Measurement Unit) regarding image based-localization.



### Project 4: Depth Map GPU Optimization

* **Required skills**: CUDA, C++
* **Challenges**: Optimize performance of challenging Computer Vision algorithm
* **Primary mentor**: Carsten Griwodz - Professor at University of Oslo and Adjunct Research Scientist at Simula Lab (Norway)
* **Secondary mentor**: Fabien Castan - Software Engineer at Mikros Image in Paris (France)

Depth map estimation is the dominant compute- and memory-intensive step in AliceVision 3D reconstruction pipeline. The goal would be to profile the current implementation and focus on the main bottlenecks. Beyond the engineering re-design of the current GPU implementation, the student will also evaluate new trade-off between computation time and quality.
