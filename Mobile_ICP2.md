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

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/mainUI.png" width="425"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/mainJava.png" width="425"/><br/>

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/manifest.png" width="425"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/submitOrder.png" width="425"/><br/>

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/getOrderSummaryMessage.png" width="425"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/calculatePrice.png" width="425"/><br/>

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/stringsRes.png" width="425"/><br/>

***

## PART2: SUMMARY (Order Summary Page)

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/summaryUI.png" width="425"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/summaryJava.png" width="425"/><br/>

***

## PART3: EMAIL (Email Client Page)

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/sendEmail.png" width="425"/><br/>

***

## PART4: DIFFICULTIES

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/emailCheck_app.png" width="215"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/emailCheck_email.png" width="215"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/emailCheck_reinstall.png" width="215"/><br/>

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/emailCheck_manifest.png" width="425"/><br/>

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/emailCheck_java.png" width="425"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP2/Documentation/emailCheck_xml.png" width="425"/>