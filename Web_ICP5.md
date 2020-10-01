Video Link - https://youtu.be/eWAiYZ5u0lk
***

# PART1: COUNTDOWN

In the countdown task that we were given, we had to make a countdown timer that would count down to a user-inputted date. In the image below, you can see that my countdown timer takes Event, Month, Day, and Year Input and counts down to the Event with that date. If you click the countdown button after submitting a passed event, you get a warning message in red. You do not have to refresh to count down to another date you submit. The console output shows how the object behind the countdown is changing.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/Oct132019.png"/><br/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/Oct132020.png"/><br/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/countdown-console.png"/><br/>
#

In the code for the countdown timer app, I made changes so that I could use Bootstrap grid to do styling. These changes were made using an npm command in the terminal, and changes were made to angular.json to the style json component to make sure that Angular would know where to look for Bootstrap.

This app could have been completed in the App Component alone, but I wanted to try making a new component. I created the clock component, and its files clock.component.ts and clock.component.html are displayed below. The file clock.component.css was deleted and, in its place, a couple lines of code were added to styles for the Component decorator in clock.component.ts. Creating the component really helped understand how Angular files communicated with each other because I could experiment with what I wanted to keep or not keep. I did the same for app.component.css.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/clock-ts.png"/><br/>
#

In the HTML file, in lines 17-39, I take the user input mentioned above and, when the countdown button is clicked, the click event calls the countDownTo function and passes the user input values when it does so.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/clock-html.png"/><br/>
#

The countDownTo function shown below turns the user inputted date into a Date object. Using the setInterval() function, for each interval of 1 second, it calculates the difference between the given Date object and the Date object for the current date and time. The difference between the dates in milliseconds in the calculated into remaining months, weeks, days, hours, minutes, and seconds, which is updated every 1-second interval. The interval is cleared if the given Date is already passed.

However, there was a big problem with clearing all of the setIntervals that would exist simultaneously when countdown button was clicked more than once. This was resolved by doing lines 28-31 where clearInterval is applied with all the values 1-10000 because setInterval usually returns values within that range. The value that setInterval returns is what is passed to clearInterval to get rid of an interval.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/clock-countDownTo.png"/><br/>
#

Finally, two-way binding is used to display the Event and one-way binding is used to display the rest of the Date/Time values in lines 3-15 of the clock.component.html file shown below.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/clock-html.png"/><br/>
#

NOTE: Because clock is a component, it would be very easy to incorporate the countdown timer into other applications just by using its selector tag <app-clock></app-clock> and using its import statements in another Angular project.
***

# PART2: TODO LIST

In the Todo List task, I completed an app that would take user text input to describe an item in a todo list. The item would be highlighted orange and the text crossed out if the complete button is clicked. The item is removed completely if the delete button is clicked. Two tems with the same description could not be added to the todo list. In the console output, you can see the items list, which hold the user-described todo items, which are added or deleted or remain unchanged from the complete button.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/todolist-screen.png"/><br/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/todolist-console.png"/><br/>
#

I used npm to save Bootstrap to my project again. I did all my coding in app.component.html and app.component.ts for this. Styles were applied inline and sparingly, not with app.component.css. Below, in this first part of the app.component.html file, I created the input box to receive the user's todo item description and the Add Item button would call the submitNewItem() function and pass the text value in the input box when it is clicked.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/todo-ts.png"/><br/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/todo-html-1.png"/><br/>
#

In submitNewItem(), if the description is not found to fit another item in the items list, the item is pushed to the items list.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/todo-submitNew.png"/><br/>
#

In the second part of the HTML template, the ngFor directive is used to iterate over the items list and, for each item in the list, create a row in a table that has three columns: complete button, the item description, and delete button.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/todo-html-2.png"/><br/>
#

When the complete button is clicked, if the item exists, the entire row for the table is changed to background color orange for the corresponding index of the todolist item. The text in the index 1 from the row is the description, and that is crossed out.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/todo-completeItem.png"/><br/>
#

When the delete button is clicked, if the item exists, the item is spliced from the items list. This means that when ngFor iterates over items again to produce the table mentioned above, it will leave out the deleted item because it is no longer in the list.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP5/Documentation/todo-deleteItem.png"/><br/>
#

In what is becoming a pattern, I found the styling difficult, but I also found that it was difficult to think about property binding. The other kinds of bindings are okay. I am also used to using more of the previous Javascript skills I have learned than the new Angular skills, which made it a little difficult.