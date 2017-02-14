# What is Mosaic
It's a "Generic Line Control" solution that can be used to improve the speed in integrating various pieces of hardware into one "line".

# Concept
Regardless of the platform, the printing technology, or the exact order of machines that make up the line, the concept is usually the same. A platform provides the host the capability to decorate or otherwise process an item and allows this fulfilled item to be traced and routed back to the "control space" of the host system. A generic line control should provide the ability to control this flow of products and orders and interface with the world around it. This should be done in a manner that allows

1. item-based tracking and reporting on production progress
2. sufficient logging and triaging capability in case things go wrong
3. managing the internal production queue to maintain efficient production levels
4. various levels of access for different users
5. flexibility in configuration for deployment in different environments with various hosts and even with different use of hardware
6. creating a familiar look and feel over platforms to ease training and usage within the same environment
7. re-use of as many components as possible (hardware modules, host interfaces)

This concept is not far from the initial thoughts we had during the development of Mosaic (the line control used within the Aladdin platforms) for this reason a lot of the work mentioned above is all ready in place and supported out of the box in Mosaic.

## Generic Components
These are reusable non platform-specific components that are part of Mosaic and can be re-used in future projects

* Logging - Provides various levels of logging to local log files and log rotation of older log files; depending on the severity the platform provides different forms of feedback to the user
* Item routing and tracking - routing of items through the platform and tracking position and process
* Flexibility of platform configuration - provides the ability to easily define the platforms logical layout to match the hardware layout
* User and credential management - support varying levels of access for different user types
* Basic module command - Re-usable infrastructure for high level control of modules (Start, Stop, Pause, Error acknowledgement)
* Test and simulation infrastructure - support testing of development in a simulated environment without having the hardware available (this includes simulation of item flow)
* Detailed control of hardware through the generic UI - for PLC code using the "BaseConcept" it is possible to provide out of the box support of changing parameters, configuration and sending commands
* Maintenance UI - a client-server UI that allows easy control of modules and uniform feedback to the user
* Parameter backup - automated backup in a centralized location of changed parameters
* Host and jobitem interface - a detailed interface to receive jobs from and provide feedback to the host environment

# Design Overview
The design is based on a modular approach. A module is an entity which adds value to an item. E.g. it can be a press with it's own PLC system and an infeed conveyor.
![](http://i.imgur.com/na0uLCM.jpg)

Each module is implemented as a separate .NET project. The final assemblies are loaded by a bootstrapper. Mosaic would not crash if a module is missing. It would just start without it and continue initializing all other modules.

## # A shell composes all modules and visualizes it as a graph. The nodes (=modules) can be moved to provide an impression of the real platform outline. A click on a node navigates into the more detailed module view.
![](http://i.imgur.com/uR7HfxT.png)

The homescreen provides already all useful informations like current item count, warnings and alarms. A click on an arrow would manually stop the item flow to a specific module.

# Hello World Example