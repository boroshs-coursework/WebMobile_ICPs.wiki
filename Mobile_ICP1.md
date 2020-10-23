Video Link - https://youtu.be/tNJtsBQgoLM
***

SUMMARY: In this ICP, we learned how to code and execute a simple Android application in Android studio. The goal of the app was a simple login app where you would login from one view called main (and be alerted of empty fields or invalid fields) and be taken to another view called home. Clicking the login button would take you to home and clicking the log out button would take you to main. The project structure is shown below. The most important files were the .xml files that determined how the GUIs looked and the .java files that determined how the logic of the buttons, alerts, and view changes would work. The App Manifest also pictured here specifies that app's activities and services, among other things.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP1/Documentation/structure.png" width="128"/>

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP1/Documentation/manifest.png" width="128"/><br/>
***

## PART1: MAIN (Login Page)

To start with, I set up the username and password inputs as well as the login button for the GUI, shown in the .xml file below. I used the designing interface in Android Studio, which was fun after I figured it out. I also added some code to the .xml file directly to style the font and the background. It was a bit difficult only because it is hard to fit everything on a small laptop screen while working.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP1/Documentation/mainUI.png"/><br/>

In the java source code below that handles the logic behind the main login page UI, I listen for a click on the login button. Once the button is clicked, I assess whether I should give an alert or change views to the home page based on the username and password input. I used alert builder to do my cancel-able alerts.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP1/Documentation/mainjava.png"/><br/>
***

## PART2: HOME (Page Besides Login)

When I set up the main UI, I also actually set up the home UI. I put a button yet again but for logging out this time. In the java file for home, there is only a few lines saying to change the view back to main if the logout button is clicked. I only had trouble here with the .xml file because I wanted to see a user icon on top of a background like shown in the screenshots. It turned out different in the emulator screens.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP1/Documentation/homeUI.png"/><br/>

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP1/Documentation/homejava.png"/><br/>
***

## PART3: THE APP

I executed all the files above including the GUI and the logic, and I got to see my app work in the emulator (screenshots below). One of the main problems with this was that the emulator takes a lot of time to start up and it uses up a lot of your computer's RAM. It made frequently checking the output of changes to the GUI after small style changes a bit difficult. Where I mentioned that I tried to overlap pictures in home UI was unsuccessful. The app still functions correctly. The screenshots below show all the functions of the app.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP1/Documentation/main.png" width="128"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP1/Documentation/alert1.png" width="128"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP1/Documentation/alert2.png" width="128"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP1/Documentation/home.png" width="128"/>