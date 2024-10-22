_To be elaborated_
_To be elaborated_
-Full automoation with driver interference
-Highway
-Unexpected object -> emergency brake (different colours to test how the driver reacts)
-Service provider gives permision to continue (safety of the driver)
-Robot ->driver
-Driver consents to continue (driver -> robot)

The implemented scenario demonstrates full automation interrupted by some necessary driver interference. The scenario takes place on the highway. In the begining of the experiment, the automated vehicle merges successfully with the existing highway traffic. Afterwards, because of the different speed limits of the highway, the robot driver accelerates the car and navigates to the desired destination, which is defined by the driver. 

At some point of the car's trajectory, there is an unexpected incident. Another driving car has crashed with a fallen tree, creating an unexpected obstacle for our autonomous car. 





Our scenario starts with a drive on the highway. 
The self-driving car is handling the entire driving task until it encounters an unexpected obstacle along the entire road. 
It will make an emergency brake, but now does not know how to solve the problem. 
The system will request an intervention from the remote control center,. 
In the mean time, it will inform the passenger(s) on what is happening via radio. 





Inform passenger --> comfort

## eHMI 
In the automated vehicle, an Human machine interface (HMI) was used in the form of a text box above the dashboard used to inform the passenger of the automated vehicle on actions that the vehicle is performing. By using interface the goal is to have a form of interaction between the passenger and the vehicle such that the passenger can be aware of the actions that the vehicle is performing in order to create a more comfortable environment which improves the trust in the automated vehicle.

The following messages can be displayed by the vehicle to inform the passenger:

![restart](https://github.com/user-attachments/assets/5ce93d92-94b6-4fe0-82b4-6e98bd881cc1)
![eHMI_Welcome](https://github.com/user-attachments/assets/4191d33e-af4b-4151-b159-97cc0f15587a)
![eHMI_merging](https://github.com/user-attachments/assets/604c3b8a-7ef0-46d1-9643-d0e084a78eda)
![eHMI_clear](https://github.com/user-attachments/assets/52b3b335-7d2f-4c97-a04b-d57319cf2ddc)
![danger](https://github.com/user-attachments/assets/f12ece51-2fd8-49f5-a421-727dde85dde9)

One of the things that can be observed from the chosen messages that can be displayed to the passenger is the colour of the message. The colour of the message can give extra weight to meaning of the message. Based on the research (Citation A W Utoyo et al 2021 IOP Conf. Ser.: Earth Environ. Sci. 729 012087
DOI 10.1088/1755-1315/729/1/012087)where the effect of colour on traffic safety was analysed it was attempted to implement this in this project. For example, Red is generally associated with stopping or danger when applied to road signs thus for the message "danger" the colour red was chosen to inform the user that the vehicle would perform an emergency braking action. The colour green is associated to starting to move, confirmation and safety. Thus the messages 'clear' and 'merging' are shown in green in order to comfort the passenger in assuring them that an action is being performed in a safe manner as these messages should only be shown once the system has evaluated that the vehicle is in a safe environment to perform its actions. Lastly, the colour blue is used in a low-intensity situation with decreased danger. So in the project blue was used to merely inform the user in a neutral manner where the condition is considered to be safe but the vehicle is not yet moving for this reason the words "welcome" and "restart" were chosen to be displayed in blue.


