#Overview
The project's repository has the following directories:
- abstraction
- config
- core
- drivers
- examples
- hardware
- libraries
- reference

#Directory Description

##abstraction
The device independent abstraction API source files will reside in this directory. Source files will reside in their own sub-directory. For example, the source file that provides gpio functionality would reside in the directory “gpio.”

##config
User editable options for the project are located in this directory.

##core
This directory stores source files that are essential to the operation of EasyMSP.

##drivers
This directory holds the device module drivers that are used with EasyMSP. Each platform has their own sub-directory here. Virtual and emulated drivers also reside here. Additionally, Non-module drivers for hardware such as Booster Packs or evaluation boards are stored here.

##examples
Example projects and source files that demonstrate how to use the EasyMSP API.

##hardware
This directory holds device dependent information for platforms, Booster Packs, Launch Pads, and evaluation boards. 

##libraries
This directory holds libraries that either use the EasyMSP API or are hardware indepentant. 

##reference
This directory holds all documentation that is related to the project, with the exception of wiki and HTML pages.