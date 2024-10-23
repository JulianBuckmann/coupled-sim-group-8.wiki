## Scenario Description

The implemented scenario demonstrates full automation interrupted by some necessary driver interference. The scenario takes place on the highway. In the begining of the experiment, the automated vehicle merges successfully with the existing highway traffic. Afterwards, because of the different speed limits of the highway, the robot driver accelerates the car and navigates to the desired destination, which is defined by the driver. 

At some point of the AV's trajectory, there is an unexpected incident. Another car has crashed to a fallen tree, creating an unexpected obstacle for our autonomous car. This is visible only very late in the trajectory, so the AV has to execute an emergency brake stop, and at the same time informs the driver that there is danger in front. After it has come to a stop, it will ask "restart?" and wait for the passenger(s)'s input. Here, the passenger can take some time to check if everyone is okay and once everyone has gotten over the initial shock, the car can continue. 
Thus, here the AV gives the human passengers some control, in when they feel safe to continue again. 

At this point, the  human driver cannot be fully aware of the environment around him as most of his vision is blocked by the tree, thus it is not safe for them to decide on whether to continue the trajectory. Almost the same goes for the robot, part of the vision is blocked so it has difficulty deciding what to do. Besides, the car is not programmed to drive on the opposite site on the highway, since it is very dangerous to go where cars come towards you up to 130 km/h. Thus, no risks can be taken, as small errors at this point could be fatal. 

In order to ensure the driver's safety, a service provider has to interfere. This external provider, who is not in the car but in a specialized office and trained for these kind of situations, is going to check, using the sensors from the AV (cameras, radars and lidars), and if applicable it could also check sensors from other AVs in the close environment, to make a well informed decision. As soon as the service provider concludes that the restart is safe to be implemented, a message that informs the human driver that everything is clear pops up. Thus, the provider gives permission for the car to restart and hands control back to the AV.





## eHMI 

In order to test the efficiency of the colored messages that pop up in the dashboard, the same experiment is executed without them. Then, useful conclusions regarding the passenger's safety and comfort can be derived.


In the automated vehicle, a Human machine interface (HMI) was used in the form of a text box above the dashboard used to inform the passenger of the automated vehicle on actions that the vehicle is performing. By using interface the goal is to have a form of interaction between the passenger and the vehicle such that the passenger can be aware of the actions that the vehicle is performing in order to create a more comfortable environment which improves the trust in the automated vehicle.

The following messages can be displayed by the vehicle to inform the passenger:

![restart](https://github.com/user-attachments/assets/5ce93d92-94b6-4fe0-82b4-6e98bd881cc1)
![eHMI_Welcome](https://github.com/user-attachments/assets/4191d33e-af4b-4151-b159-97cc0f15587a)
![eHMI_merging](https://github.com/user-attachments/assets/604c3b8a-7ef0-46d1-9643-d0e084a78eda)
![eHMI_clear](https://github.com/user-attachments/assets/52b3b335-7d2f-4c97-a04b-d57319cf2ddc)
![danger](https://github.com/user-attachments/assets/f12ece51-2fd8-49f5-a421-727dde85dde9)

One of the things that can be observed from the chosen messages that can be displayed to the passenger is the colour of the message. The colour of the message can give extra weight to meaning of the message. Based on the research (Citation A W Utoyo et al 2021 IOP Conf. Ser.: Earth Environ. Sci. 729 012087
DOI 10.1088/1755-1315/729/1/012087) where the effect of colour on traffic safety was analysed it was attempted to implement this in this project. For example, Red is generally associated with stopping or danger when applied to road signs thus for the message "danger" the colour red was chosen to inform the user that the vehicle would perform an emergency braking action. The colour green is associated to starting to move, confirmation and safety. Thus the messages 'clear' and 'merging' are shown in green in order to comfort the passenger in assuring them that an action is being performed in a safe manner as these messages should only be shown once the system has evaluated that the vehicle is in a safe environment to perform its actions. Lastly, the colour blue is used in a low-intensity situation with decreased danger. So in the project blue was used to merely inform the user in a neutral manner where the condition is considered to be safe but the vehicle is not yet moving for this reason the words "welcome" and "restart" were chosen to be displayed in blue.

## Videos
video without HMI activated
https://youtu.be/caVw4tFDjDE

video with HMI activated
https://youtu.be/h27kN1wJDeo
