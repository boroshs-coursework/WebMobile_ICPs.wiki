Video Link - https://youtu.be/gbHGzJRDIyI
***

# RECIPE & RESTAURANT WEBPAGE USING API

In this ICP, we are tasked with making an Angular webpage that uses the EDAMAM and FourSquare APIs to present information about recipes for a user-inputted food and restaurants that sell the food nearby a user-inputted location, respectively. The page with the console output is shown below. My code sends a GET request to the APIs, collects specific information from the response, and puts them in arrays (printed in the console along with the user input). The array values are displayed in the template html using data binding. The files I worked on out of the given source code was **search-recipe.component.html** (from now on, html) and **search-recipe.component.ts** (from now on class file), which are the API service files.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP6/Documentation/webpage.png"/><br/>

Additionally, this code from the html file shown right below provides the form that the user uses to input the food and the location values.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP6/Documentation/input-html.png"/><br/>

Initially it was hard to figure out where everything went and even what files to edit. Eventually, I narrowed it down to these two files and was able to determine and write comments next to each portion of html or class code what it was for.
***

# PART1: RECIPE API

In this part I will explain the class file and html file components that deal with the recipe API. In the class file code below, its shows various variables that will hold values like the user input, the selected values of the GET response, imports, dependencies, and the user input variables. This is above the code for the getVenues function that sends the API requests after the user clicks submit on the above webpage/in the input html section shown.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP6/Documentation/class.png"/><br/>

This (below) is the getVenues code pertaining to the recipe API. If there is a user input, the html instance that is created above in the class file makes a GET request to the EDAMAM API using the keys and ids as well as the user input in the GET url. If a response is received, then specific values from the response are extracted and mapped to each element of the recipeList array. A failed response causes a alert window to pop up.

It was a bit difficult to do the API request because I had never done it before, so I just did it in small parts until it worked.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP6/Documentation/recipe-ts.png"/><br/>

Then, in the html template, the ngFor directive is used to iterate through the recipeList array and display for each element the specific values we extracted.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP6/Documentation/recipe-html.png"/><br/>
***

# PART2: RESTAURANT API

This is the getVenues code pertaining to the restaurant API. And it does similar things to the EDAMAM API, except the GET url and the extraction of the values from the response are different for the FourSquare API.

I was pretty confident about doing the API request after the recipe API, but I had more trouble figuring out the url for the FourSquare API. Eventually, I just kept using the try it out function of the FourSquare Developer site and copy and pasted what worked into the class file. I kept experimenting with small parts until I had small successes and could move on. Finally, I also had a problem with accessing the JSON for the API responses because they were so nested I could not figure out how to get the values I needed. I just kept doing console.log until I got the correct values and they put it into the actual code.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP6/Documentation/loc-ts.png"/><br/>

Then, in the html template, the ngFor directive is used to iterate through the venueList array and display for each element the specific values we extracted.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP6/Documentation/loc-html.png"/><br/>