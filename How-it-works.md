# How it Works

The Parking Simulation System is intended to allow for easy management of large parking lots by providing users with a visual representation of a lot to simplify and expedite the parking process.

## The Web Site
To do so users will access the Parking Simulation System website to search for a lot or building on the Fresno State campus.
![](https://i.imgur.com/cyosA8V.png)
![](https://i.imgur.com/q2gXaOR.png)
![](https://i.imgur.com/surMOvw.png)

run through of the website
## The BackEnd
The PDS uses an Arducam (OV5647) to detect available and unavailable parking spaces. Images obtained from the camera along with specific information about the location of each parking space will be processed by a Raspberry Pi 3 to determine if a parking space is available or unavailable. This information will then be forwarded to a web application which, in turn, will graphically display the parking lot to the user by utilizing a Google API.

![](https://s9.postimg.cc/ao3x4wqz3/workflow.png)

with the help of Canny Edge, a picture taken will go through image recognition  to determine if a spot is available or unavailable.
![](https://i.imgur.com/5YFc8DG.png)