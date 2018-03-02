1. <a href="#introduction">Introduction</a>
1. <a href="#characteristics">Software characteristics</a>
3. <a href="#requirements">Software requirements</a>

<a name="introduction"/>

## 1 Introduction
Found in this section is an overview and description of the document along with a table of terms used in throughout the document along with their definitions.

### 1.1 Purpose
This document provides a thorough description of the Parking Simulation System (PSS). Sections 2 and 3 below provide a more in-depth description of the system.

### 1.2 Terms Used

![](https://i.imgur.com/HEJOkHo.png)

<a name="characteristics"/>

## 2 System characteristics

### 2.1 System Overview
The Parking Simulation System is intended to allow for easy management of large parking lots and provide users with a visual representation of them in an effort to simplify and expedite the parking process.

The PSS uses various ultrasonic (HC-SR04) sensors to detect available and unavailable parking spaces. Information sent from the sensors is then processed by a Raspberry Pi 3. This information is then forwarded to a server (Pi Zero) and sent to a web application which, in turn, graphically displays the parking lot to the user. Users can also reserve available parking spaces which will be marked as unavailable by the system.

![](https://i.imgur.com/Lyhxr7i.png)

### 2.3 System Functionality

### 2.4 System Constraints
Following are constraints to which the system is limited:
* Sensors must be positioned in the right location with respect to the vehicles to ensure proper readings.
* Internet connection must be available to the Pis.
* Users must have internet connection when accessing the application.

<a name="requirements"/>

## 3 System requirements
This section lists all of the system's functional and non functional requirements including a description, rational, and dependency (if applicable).

**FID: FR1**
Name: Calculate distance
DESC: The system must calculate distance readings from the sensor data
RAT: To determine if a vehicle is in the parking spot

