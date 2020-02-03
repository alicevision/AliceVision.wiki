AliceVision provides a fully integrated framework for 3D reconstruction, photomodeling and camera tracking. We aim to provide a strong software basis with state-of-the-art computer vision algorithms that can be tested, analyzed and reused to foster open science. Links between academia and industry is a requirement to provide cutting-edge algorithms with the robustness and the quality required all along the visual effects and shooting process.
This open approach enables both us and other users to achieve a high degree of integration and easy customisation for any 3D Computer Vision pipeline.
Beyond our project objectives, open source is a way of life. We love to exchange ideas, improve ourselves while making improvements for other people and discover new collaboration opportunities to expand everybody’s horizon.

Here is a list of topics we would like to develop with students:
* [Project 1: Meshroom Visualization Modules](#project-1-meshroom-visualization-modules)
* [Project 2: Color Chart Detection and Image Calibration](#project-2-color-chart-detection-and-image-calibration)
* [Project 3: Mesh Denoising Algorithm](#project-3-mesh-denoising-algorithm)


### Project 1: Meshroom Visualization Modules

* **Required skills**: Qt/Qml, UX, Python
* **Challenges**: Design and experiment multiple visualization tools for image matching, feature matching, and visibility in Structure-From-Motion
* **Primary mentor**: Fabien Castan - Software Engineer at Mikros Image in Paris (France)
* **Secondary mentor**: Yann Lanthony - Software Engineer at Mikros Image in Paris (France)

The objective is to create new visualization modules in QML for Meshroom to enable the visualization and inspection of the image graph (created by the ImageMatching node), the feature matches between pairs of images (created by the FeatureMatching node) as well as the 2D observations of 3D landmarks.
The student developer will design and implement new user interactions to extract and visualize relevant information from large amounts of data.

### Project 2: Color Chart Detection and Image Calibration

* **Required skills**: C++, Image Processing, Computer Vision
* **Challenges**: Color calibration
* **Primary mentor**: Fabien Castan - Software Engineer at Mikros Image in Paris (France)
* **Secondary mentor**: Jean Melou - PhD at Toulouse INP (France)

The ambition is to detect color checkers (Macbeth) in shooting images and use them to calibrate colors between images from multiple devices.
The student developer will test and evaluate multiple implementations (from simple implementations like [colour-science](https://github.com/colour-science/colour-checker-detection) (BSD implementation), to machine learning based solutions like [Fernandez 2018](https://github.com/pedrodiamel/colorchecker-detection) (MIT implementation).
This pre-processing step will be useful for texturing in 3D reconstruction as well as for HDRI creation.

### Project 3: Mesh Denoising Algorithm

* **Required skills**: C++, Image Processing, Computer Vision
* **Challenges**: Use new information from 3D reconstruction as constraints for mesh denoising
* **Primary mentor**: Fabien Castan - Software Engineer at Mikros Image in Paris (France)
* **Secondary mentor**: Simone Gasparini - Assistant Professor at Toulouse INP, Visiting Professor at University of Clermont Auvergne (France)

The objective is to test and evaluate multiple mesh denoising algorithms like [Zhang 2017](https://github.com/bldeng/MeshSDFilter) (BSD implementation) , and [Zhang 2015](https://github.com/bldeng/GuidedDenoising) (LGPL implementation). We know that these techniques are sensitive to parameters and difficult to use in practice. So the student developer will integrate new inputs extracted from the 3D reconstruction (color and uncertainty) as new constraints for the denoising.
