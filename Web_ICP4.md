Video Link - https://youtu.be/DFJvwJzGPC0
***

# PART1: HOVER
#
In this portion, Javascript was used in the upDate function to select elements by the preview class so that whenever the mouse would hover over these elements, the inner html text of the main big element with id image would be changed and the background image url would also be changed. This is marked in red.

For the unDo function, when the mouse was no longer on the preview class elements, the main big element with id image would have its inner html changed back to the original text and the background image url would go back to being empty. Both of these were not difficult functions and demonstrated how to deal with Javascript objects.
#
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP4/Documentation/1.png"/><br/>

Here, it is shown that when you hover your mouse over each image, the text and image is changed in the big image. Also, the big image goes back to normal when the mouse is elsewhere.
#
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP4/Documentation/2.png"/><br/>
***

# PART2: TITLE
#
In the given code for the search bar, it would take a input as a github id and, if it exists, retrieve and print the GitHub information using the API. In this code, first, after the event of the enter button being pressed in the search bar element happens, the getGithubInfo function is called. This function that was written sends a get request and returns that response back to the event function. I found this difficult for a little bit because I kept trying to do it asynchronously and was confused about how to return a value. Most examples are asynchronous and I forgot to change the variable in the open function.
#
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP4/Documentation/3.png"/><br/>

Using the returned object which is parsed into JSON, it the username value exists in the JSON, the noSuchUser function is called. It empties or defaults/clears any elements in the three elements that require attention under id profile element, h2, class avatar, and class information. Then, it produces the following two visuals in a fade in, fade out animation. This animation took some time and was hard to achieve properly because I re-executed it many times to observe the fade in and fade out until it seemed okay and did not interfere with the readability of the text. It was also a little difficult to make sure the fade in/fade out was delayed and that the correct text faded in or faded out.
#
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP4/Documentation/4.png"/><br/>
#
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP4/Documentation/5.png"/><br/>

Finally, if username value exists in the JSON object, the showUser function is called and is passed the object. The API is used to access the different elements, name, id, avatar_url, and http_url. Some elements like a picure in the class avatar element and a link in the class information element were added. Finally, before running the code to post the information, clearSearch function was used to empty/clear the places where these changes were added if an image was detected. Otherwise, searching for valid github users would keeping adding and adding pictures, names, links, and ids to the page.
#
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP4/Documentation/6.png"/><br/>