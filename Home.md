Welcome to the coupled-sim-group-8 wiki!

# Log: 
This page contains the log that was kept during the project, for further celebration on the scenario in the experiment please view the Scenario Description page https://github.com/JulianBuckmann/coupled-sim-group-8/wiki/Scenario-description
## Meeting 10/09 

In the first meeting we have oriented ourselves on the cases in the book. We decided that we want to work on the use case Interstate Pilot Using Driver for Extended Availability.
Next meeting will be 12/09.


## Meeting 12/09

We tried to familiarize ourselves with unity. So far, we got a host and client from different computers, but could not find each other yet. Only the objects at the original spawn points. 

Then we looked through some of the files, objects and code, but we are unsure on where to start, and if we should even be 'touching' these or create new files. 

Questions
* Are we supposed to program a fully self-driving car or just show the interactions between vehicle and users?
* Where can we find more basic information on this Unity project? (e.g. the important packages, environment, etc.)
* Should we be changing some of the code files, create new ones, or both?


## Meeting 13/09

Today we managed to start a game with an automated car, a manually driven car and a pedestrian, and go to the same location. 
Pavlo explained that the automated car drives around waypoints (found in base-WPx). We are playing around with these to change the directory of the car.
The goal before the next meeting is to create a proper routing along the highway for the automatically controlled car. 


## Meeting 17/09
We have worked on different routes for the AV. We want to implement several points in the experiment, which is where we will be working on next time.

Action points: 
* Julian: create notification to exit highway
* Giannis: overtaking (slower) car on highway
* Sterre: Emergency brake for obstacle + waiting for input to continue.

## Meeting 20/09
We are still working on the sub-scenarios of last meeting. However, in the next meeting we will decide on the best choice for the rest of the project, since we have been told that we only need to work out 1. If we manage to solve the problems in the sub-scenarios early, we may combine them to create a more extensive scenario.
We are struggling with applying the contents of the lectures into the project thus far, so next week we will focus more on the course material and how we can apply this into Unity. 

## Meeting 24/09
Today we decided that from now on, we want to work on the experiment with the emergency brake. An unexpected obstacle is blocking the highway and the AV does not know how to proceed, so it will wait for input. 
Besides, we have discussed with other groups on how to implement extra vehicles into the existing unity file and how to add path planning to the vehicle.
Adding more vehicles on the highway is crucial for our scenario to be more realistic. 

This is what we found on how to add AVs:
> Somewhere in the settings change driver to pedestrian: player avatar script change to pedestrian

The first car with preplanned route is now added.


## Meeting 01/10
We agreed to finish way point route to the self driving car.
The plan for next Friday is to try and combine the two existing experiments (we have now one version with the obstacle and one with the extra car) to have a scenario where something goes wrong.

We also agreed to start including more images of the project in the wikilog to further describe what we are working on from now on.

![image](https://github.com/user-attachments/assets/ecd444a6-2711-44de-8286-6e8ad1009353)
moving vehicles have been added to the highway section of the map so that the automated vehicle will have traffic to merge into when entering the highway.


## Meeting 04/10 

Today we received feedback from Marieke Martens. She helped us visualize how to show human centered design in our scenario. 

We managed to add multiple self driving cars into the environment, to make the scenario more realistic. 
However, we did not yet combine this into one project, so we will continue on this next week.

Besides, we added a new page into our Wiki, where we will add the scenario in more detail, so as to focus more on what our thoughts and plans with the scenario are instead of just randomly programming. 

## Meeting 09/10
Today we elaborated on the scenario, started a powerpoint and tried adding messages in unity.

Here we added the option:
![image](https://github.com/user-attachments/assets/c3f8f161-dc00-4b70-ab86-7228083d1748)
This image is added in assets, animations, colour and then we had to change the image to sprite
![eHMI_Welcome](https://github.com/user-attachments/assets/88664031-6bb6-4236-84d9-4ccf90d9a9cd)
Then we can unflip the sign in static eHMI- sprite


## Meeting 11/10
Today we got feedback from Pavlo. The experiment is fine, the most important thing for now is to add more information on the wiki page. So next week, we will finalize the experiment and add more Unity code and thought processes on here. 


## Meeting 18/10
We are finalizing the experiment now, which means we are finetuning the circuit of Waypoints the car takes, adding more cars, passenger messages in the AV, and details. 

Since we cannot work in the same version at the same time, we have divided the action points into a list for next meeting.

To do list before next Tuesday
- Giannis: add AVs in the other direction
- Sterre: add crashed car with smoke and more standing trees in the main scene + improve the waypoint circuit.
- Julian: add the buttons for the messages (like welcome, clear, restart, danger)

Here is a visualization of what we worked on:

![image](https://github.com/user-attachments/assets/bd1968ae-12f2-4683-835f-a1dcb83a5b38)
image shows vehicles driving in both directions and a crashed car on the highway which form the scenario of something going wrong.
In this case it can be seen that the yellow smart is driving around the highway in a clockwise direction, the orange smart is driving in a counter clockwise direction and the grey firebird has crashed into the fallen tree.

## Meeting 22/10
The to do list from last meeting is finished and the Unity experiment is mostly finalized.
Updated the scenario description with regard to the HMI

to do: 
-  make a video of the scenario
-  elaborate the description of the scenario