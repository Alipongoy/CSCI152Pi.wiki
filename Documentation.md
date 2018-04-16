1. <a href="#introduction">Introduction</a>
1. <a href="#characteristics">Software characteristics</a>
3. <a href="#requirements">Software requirements</a>

<a name="introduction"/>

## 1 Introduction
Found in this section is an overview and description of the document along with a table of terms used in throughout the document along with their definitions.

### 1.1 Purpose
This document provides a thorough description of the Parking Simulation System (PSS). Below, sections 2 and 3, provide a more in-depth description of the system.

### 1.2 Terms Used

![](https://i.imgur.com/HEJOkHo.png)

<a name="characteristics"/>

## 2 System characteristics

### 2.1 System Overview
The Parking Simulation System is intended to allow for easy management of large parking lots and provide users with a visual representation of them in order to simplify and expedite the parking process.

### 2.3 System Functionality
The PSS uses various ultrasonic (HC-SR04) sensors to detect available and unavailable parking spaces. Information sent from the sensors will be processed by a Raspberry Pi 3. This information will be forwarded to a server (Pi Zero) and sent to a web application which, in turn, will graphically display the parking lot to the user by utilizing a Google API. Users can also reserve available parking spaces which will be marked as unavailable by the system.

![](https://i.imgur.com/Lyhxr7i.png)
###### Figure 1-Communication Flow 

### 2.4 System Constraints
Following are constraints to which the system is limited:
* Sensors must be positioned in the right location with respect to the vehicles to ensure proper readings.
* Internet connection must be available to the Pis.
* Users must have internet connection when accessing the application.

<a name="requirements"/>

## 3 System requirements
This section lists all of the system's functional and non functional requirements including a description, rational, and dependency (if applicable).

#### 3.1.1 Functional requirement 1

**FID: FR1**<br/>
Name: Take an Image<br/>
DESC: The system must take an image to be used for image subtraction.<br/>
RAT: To determine if a vehicle is in the parking space
#### 3.1.2 Functional requirement 2

**FID: FR2**<br/>
Name: Is spot taken<br/>
DESC: If a parking space is taken by a vehicle, the system must be able to detect it. It must do so by first determining the change in an image:<br/>
* After image subtraction the resulting image will be scanned in certain squares pixel by pixel to determine if available or unavailable.
RAT: In order to detect which parking spaces are available and unavailable.<br/>
DEP: FR1
#### 3.1.2 Functional requirement 2

**FID: FR3**<br/>
Name: Send data to Webserver<br/>
DESC: Should a parking space be available or unavailable , the system must transmit this data to our web server hosted by a secondary Pi, to be used for displaying the data.
RAT: to transmit data to our web server.<br/>
DEP: FR2
