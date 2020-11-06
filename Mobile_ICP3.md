Video link - https://youtu.be/25HT5DJxj0Y

***

## SUMMARY: THE APP

In this ICP, we make an app that has a scrollable list of earthquakes in the Main Acitivy with information for each earthquake taken from an API. If an earthquake list item is clicked, there is a redirect to a browser window that contains more information about the earthquake. This was in general an easy ICP that caused little problem. If it had to be made easier, the relevant todo items #1-3 in the ICP could point out specific functions not mentioned directly in the lesson that would be needed for the string and JSON operations, which is where I got a little stuck looking up information.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP3/Documentation/equake_activity.png" width="170"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP3/Documentation/equake_uri.png" width="170"/><br/>

Below is the structure of the project along with the Earthquake class file describing an Earthquake object (used for each item in the list).

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP3/Documentation/moreSS/proj_struct.png" width="425"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP3/Documentation/moreSS/earthquake.png" width="425"/><br/>

The Main Activity, EarthquakeActivity uses an AsyncTask to make a network call to the API to get the earthquake info/Earthquake objects (by calling queryUtils) for a given URL and to update the user interface with that data and an Adapter.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP3/Documentation/moreSS/earthquakeActivity.png" width="425"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP3/Documentation/moreSS/queryUtils.png" width="425"/><br/>

An Adapter takes content from the Earthquakes list and converts each item into a view that is placed in the group view ListView, which displays it as a scrollable list.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP3/Documentation/moreSS/earthquakeAdapter1.png" width="425"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP3/Documentation/moreSS/earthquakeAdapter2.png" width="425"/><br/>

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP3/Documentation/moreSS/activity_xml.png" width="280"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP3/Documentation/moreSS/list_xml.png" width="280"/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP3/Documentation/moreSS/item_xml.png" width="280"/><br/>

***

#### TODO1: Create a URL from the requestUrl string and make a GET request to it.

Done in QueryUtils.java

I make a new URL object and use HttpURLConnection object to make a GET request to it. I send a message to log if the response for the request was not successful AKA 200.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP3/Documentation/todo1.png" width="425"/><br/>

***

#### TODO2: Read from the Url Connection and store it as a string(jsonResponse).

Done in QueryUtils.java

I take information from the open URL Connection as a stream and add each line of information to a StringBuilder object. I store the StringBuilder as a string.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP3/Documentation/todo2.png" width="425"/><br/>

***

#### TODO3: Parse the jsonResponse string obtained in step 2 above into JSONObject to extract the values of "mag","place","time","url"for every earth quake and create corresponding Earthquake objects with them. Add each earthquake object to the list(earthquakes) and return it.

Done in QueryUtils.java

I turn the string into a JSON object and for each earthquake, I parse the Earthquake object/list item values by using the API documentation. All the earthquakes are in "features" and each earthquake has the needed values in "properties". I use the values to make the Earthquake objects and add them to a List that is returned.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP3/Documentation/todo3.png" width="425"/><br/>

***

#### TODO4: Create a new intent to view the earthquake URI. Send the intent to launch a new activity.

Done in EarthquakeActivity.java

Added an implicit intent to launch a browser page looking up the URL associated with the Earthquake object/list item. If the intent does not work, I use Toast and the log to send a message.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP3/Documentation/todo4.png" width="425"/><br/>

***

#### TODO5: Add internet permission.

Done in AndroidManifest.xml

Just added one line to be able to make network calls and use API.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Mobile/Mobile_ICP3/Documentation/todo5.png" width="425"/><br/>