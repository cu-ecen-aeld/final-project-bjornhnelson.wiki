TBD: Fill in all sections below, Writing "N/A" if a section is not applicable to your project.

# Overview
TBD: Add your project overview, including goals and motivation.
Include at least one block diagram showing all hardware components and interactions.


# Target Build System
We will use Yocto as a target build system for both the server and client.

# Hardware Platform
* Raspberry Pi 3B / 4
* BME280 sensor
* Raspberry Pi Camera Module V2

# Open Source Projects Used
* [Raspberry Pi platform documentation](https://www.raspberrypi.com/documentation/)
* [MQTT messaging protocol](https://mqtt.org/)

# Previously Discussed Content
* Socket code from Assignment 6
* Yocto setup scripts from Assignment 6

# New Content
* Camera driver
* Client - server code between Raspberry Pi boards
* MQTT protocol
* IPC - Interprocess communication - message queue
* Sensor Interfacing - Raspberry Pi using I2C Driver implmentation

# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

# Source Code Organization
TBD: Modify the content below:

Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

# Group Overview
The division of work between team members is described below.

## Team project members:
* Bjorn Nelson:
  * Yocto setup for server
  * Camera driver, image processing
  * MQTT integration
* Mehul Patel:
  * Yocto setup for client
  * BME280 sensor calibration, I2C/UART interfacing
  * MQTT integration

# Schedule Page
[Link to schedule](https://github.com/cu-ecen-aeld/final-project-bjornhnelson/wiki/Schedule-Page)