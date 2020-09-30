Video Link - https://youtu.be/
***

# PART1: COUNTDOWN
In the countdown task that we were given, we had to make a countdown timer that would count down to a user-inputted date. In the image below, you can see that my countdown timer takes Event, Month, Day, and Year Input and counts down to the Event with that date. If you click the countdown button after submitting a passed event, you get a warning message in red. You do not have to refresh to count down to another date you submit.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/Oct132019.png"/><br/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/Oct132020.png"/><br/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/countdown-console.png"/><br/>
#

In the code for the countdown timer app, I made changes so that I could use Bootstrap grid to do styling. These changes were made using an npm command in the terminal, and changes were made to angular.json to the style json component to make sure that Angular would know where to look for Bootstrap.

This app could have been completed in the App Component alone, but I wanted to try making a new component. I created the clock component, and its files clock.component.ts and clock.component.html are displayed below. The file clock.component.css was deleted and, in its place, a couple lines of code were added to styles for the Component decorator in clock.component.ts. Creating the component really helped understand how Angular files communicated with each other because I could experiment with what I wanted to keep or not keep. I did the same for app.component.css.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/clock-ts.png"/><br/>

In the HTML file, in lines 17-39, I take the user input mentioned above and, when the countdown button is clicked, the click event calls the countDownTo function and passes the user input values when it does so.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/clock-html.png"/><br/>

The countDownTo function shown below turns the user inputted date into a Date object. Using the setInterval() function, for each interval of 1 second, it calculates the difference between the given Date object and the Date object for the current date and time. The difference between the dates in milliseconds in the calculated into remaining months, weeks, days, hours, minutes, and seconds, which is updated every 1-second interval. The interval is cleared if the given Date is already passed.

However, there was a big problem with clearing all of the setIntervals that would exist simultaneously when countdown button was clicked more than once. This was resolved by doing lines 28-31 where clearInterval is applied with all the values 1-10000 because setInterval usually returns values within that range. The value that setInterval returns is what is passed to clearInterval to get rid of an interval.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/clock-countDownTo.png"/><br/>

Finally, two-way binding is used to display the Event and one-way binding is used to display the rest of the Date/Time values in lines 3-15 of the clock.component.html file shown below.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/clock-html.png"/><br/>

NOTE: Because clock is a component, it would be very easy to incorporate the countdown timer into other applications just by using its selector tag <app-clock></app-clock> and using its import statements in another Angular project.
***

# PART2: TODO LIST
aaa

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/todolist-screen.png"/><br/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/todolist-console.png"/><br/>
#

aaa

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/todo-html-1.png"/><br/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/todo-html-2.png"/><br/>
#

aaa
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/todo-ts.png"/><br/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/todo-submitNew.png"/><br/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/todo-completeItem.png"/><br/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/todo-deleteItem.png"/><br/>