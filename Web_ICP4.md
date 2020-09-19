Video Link - https://youtu.be/juZXmWH3Gr8
***

# PART1: HOVER
In this portion, Javascript was used to change one image to a different, preview image that the mouse was hovering over.

Elements of the preview class (the smaller images) called upDate with the preview object (this) whenever the mouse would hover over these elements. In the upDate function, the inner html text and the background image url of the element with id image would be changed to values of the preview image. This is marked in red in the code.

Next, the unDo function was called when the mouse was no longer detected over the preview class elements. unDo would change, in the id image element, the inner html back to the original text and the background image url back to being empty. This is marked in yellow in the code. Both of these were not difficult functions and demonstrated how to deal with Javascript objects.
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP4/Documentation/1.png"/><br/>
#

Here, it is shown that when you hover your mouse over each preview image, the text and image is changed in the preview box. Also, the big preview box goes back to normal when the mouse is elsewhere.
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP4/Documentation/2.png"/><br/>
***

# PART2: GITHUB USER FINDER
In this part, we used the Github API to return information about a github user after entering their username into the search bar. The given code below for the search bar would take an input from the search bar, and call the getGithubInfo function to retrieve from the API and return a JSON object, if the username is valid/produces the 200 status, with the GitHub information or, if the username is invalid, shows an error message.

In this code (in the left image below), first, after the event of the enter button being pressed in the search bar element happens, the getGithubInfo function (in the right image below) is called and is passed whatever was in the searchbar before enter key was pressed. getGithubInfo sends a GET request using the passed value in the url for the Github API and returns that response from GET back to the event function. I found coding getGithubInfo difficult for a little bit because I kept trying to do it asynchronously and was confused about how to return a value. Most examples are asynchronous, and I forgot to change the variable in the open function from true to false (for the property is asynchronous) while I was making mistakes.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP4/Documentation/7.png" width="580" height="400"/><img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP4/Documentation/8.png" width="300" height="200"/><br/>
#

A response without 200 status means the noSuchUser function is called. It first empties or clears with clearSearch function any elements in the three elements that require attention under id profile element, tag h2, class avatar and class information. Then, it produces the following two visuals in a fade in, fade out animation. This animation took some time and was hard to achieve properly because I re-executed it many times to observe the fade in and fade out until it seemed okay and did not interfere with the readability of the text. It was also a little difficult to make sure the fade in/fade out was delayed and that the correct text faded in or faded out.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP4/Documentation/3.png"/><br/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP4/Documentation/4.png" width="430" height="400"/><img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP4/Documentation/5.png" width="430" height="400"/><br/>
#

Finally, if the GET is successful, the showUser function is called and is passed the JSON object parsed from the response text. The API is used to find labels to access the different elements like name, id, avatar_url, and http_url in the JSON. Some elements like a picture in the class avatar element and a link in the class information element were added. Finally, before running the code to post the information, clearSearch function was used to empty/clear the places where these changes were added if an image was detected in tag h2 element, meaning a search had been performed. Without clearSearch, searching for valid github users would keeping adding and adding pictures, names, links, and ids to the page until the page is refreshed. I struggled a little with where to put the clearSearch to make sure information still showed up, but the components that involved accessing JSON and using jQuery to change and modify the h2, avatar, and information elements was simple.
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP4/Documentation/6.png"/><br/>