Video link - https://youtu.be/8KufMmaE0bE

***

## SUMMARY: THE APP

In this ICP, we implement what we learned about views, layouts, and intents to make a pizza ordering app. In the app, you have a main page with the pizza order form. It takes the user inputs (there are alerts for some high and low quantity values) and, when the summary button is clicked, sends that data to the summary activity using an explicit intent. We switch over to the summary activity page, display the shared data using an intent, and its go to order button takes you back using an explicit intent to the fresh order form on the main page. Fill it out again then click the submit button on the main activity to use an implicit intent to pass the summary information to any email client. The most important files are **AndroidManifest.xml, MainActivity.java, activity_main.xml, SummaryActivity.java, activity_summary.xml, and strings.xml**.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/projectStruct.png" width="170"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/appIcon.png" width="170"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/appLow.png" width="170"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/appHigh.png" width="170"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/appMain.png" width="170"/><br/>

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/appSummary.png" width="170"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/appGoToOrder.png" width="170"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/appEmailErr.png" width="170"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/appEmail1.png" width="170"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/appEmail2.png" width="170"/><br/>

***

## PART1: MAIN (Ordering Page)

The activity_main.xml has the UI for the main activity and the MainActivity.java has the logic. The most important additions to the xml were the two buttons. The submit button calls sendEmail and the summary button calls submitOrder in the java file.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/mainUI.png" width="425"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/mainJava.png" width="425"/><br/>

Both the summary and main activity are added to the manifest so that intents can be used to switch between the activities and pass data between them. The button summary calls submitOrder. In the function, you use an explicit intent to switch to the summary activity and to send data from the input form and the getOrderSummaryMessage function to the summary page.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/manifest.png" width="425"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/submitOrder.png" width="425"/><br/>

getOrderSummaryMessage and calculatePrice functions are important for processing the user inputs to calculate the price of the pizza based on which toppings options have their checkboxes checked. For this app, here changes were made to these functions and some other parts to change the source code (for coffee ordering) to pizza ordering app and add additional options for toppings.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/getOrderSummaryMessage.png" width="425"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/calculatePrice.png" width="425"/><br/>

Finally, some changes were made to the string.xml resource which has strings resources and data that can be used in the java files and xml files.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/stringsRes.png" width="425"/><br/>

***

## PART2: SUMMARY (Order Summary Page)

The activity_summary.xml has the UI for the main activity and the SummaryActivity.java has the logic. When you click the summary button on main activity you come to summary activity and the onCreate is called. In onCreate, an intent is used to get the data shared from the main page order form. This data is displayed by setting a text view with the data. Clicking the go to order button on the summary page calls the goToOrder function in the java file. It uses an explicit intent to switch back to the main activity. The main activity will be cleared because we are not saving state in this ICP.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/summaryUI.png" width="425"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/summaryJava.png" width="425"/><br/>

***

## PART3: EMAIL (Email Client Page)

Back on the main activity, when you click the submit button, sendEmail is called. Send email takes some input values like name, email, and the summary mentioned before to create a string that can be parsed into the address, subject, and body portions of the email. This string is used with an implicit intent to switch from the main activity, open any email client, and start an email with address, subject, and body filled out with the shared data.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/sendEmail.png" width="425"/><br/>

***

## PART4: DIFFICULTIES

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/emailCheck_app.png" width="215"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/emailCheck_email.png" width="215"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/emailCheck_reinstall.png" width="215"/><br/>

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/emailCheck_manifest.png" width="425"/><br/>

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/emailCheck_java.png" width="425"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/emailCheck_xml.png" width="425"/>