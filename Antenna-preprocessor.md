# Antenna (FeatureIDE) preprocessor project creation

To create a new Antenna project with FeatureIDE, we create the FeatureIDE project and in _Select a composer_ window we select Antenna as the composer. We finish with project creation.

Since we need Maven project for managing the dependencies, we need to convert Java project into the Maven project. To do this we need to right click the project and select _Configure -> Convert to Maven project_. Next we configure Maven project with desired name, build configuration and dependencies. It results in Maven project with Antenna and FeatureIDE support.

# Feature configuration

We create separate features in _model.xml_ file using FeatureIDE modelling tool. The example of such feature configuration is shown below:

![image](https://user-images.githubusercontent.com/49846331/192114176-0745ce21-7944-4f17-8cfa-2b45ead1a258.png)

In this example we have 4 optional features: Authentication, Color, Encryption and Logging. These features can be separately enabled/disabled. After the file is saved the feature management happens in _configs/default.xml_ file and directly influences the code that is enabled (thanks to Antenna preprocessor).

# How to code with Antenna?

Antenna uses the following annotations: #if _expression_, #elif _expression_, #else, and #endif. The annotation starts with if-statement and ends with endif-statement. Expression is a feature name that enables the code put between if-endif. Below is example how to use the processor:
![image](https://user-images.githubusercontent.com/49846331/192114319-b99c46a0-cd46-4972-8e92-c825f03c5cb6.png)

The left-hand side of the code shows how the code looks like when _Beautiful_ feature was enabled and right-hand side shows _Wonderful_ feature. Once configuration in _configs/default.xml_ file is changed and the file is saved, the Antenna preprocessor comments out the disabled parts and uncomments the enabled features __automatically__.