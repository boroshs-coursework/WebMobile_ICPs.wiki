Video Link - https://youtu.be/uurfQUvvPMQ
***

SUMMARY: In this ICP, we add an update and delete functionality to the Library Management System code that we are given. For this, we add changes to **book.js**, **book-edit.component.ts**, and **book-edit.component.html** files. After I added functionality, I added some changes to various css and html files, so that I could change the background a little. I initially wanted to have a different background image for each page that was routed to, but I found that difficult to complete within the deadline. I would have been fun to add more style changes so I should consider completing the functionality on a separate day.

# PART1: ADD DELETE

For this part to work, we only had to add the following code in book.js under DELETE BOOK comment. This was a small and easy change to make and try out.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP7/Documentation/route.png"/><br/>

The following are some screenshots showing that delete button works.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP7/Documentation/del1.png"/><br/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP7/Documentation/del2.png"/><br/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP7/Documentation/del3.png"/><br/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP7/Documentation/del4.png"/><br/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP7/Documentation/del5.png"/><br/>
***

# PART2: ADD UPDATE

For this part to work, we had to add the following code in book.js under UPDATE BOOK comment. We also had to add code to the book-edit.component.ts and book-edit.component.html files. The code for these was highly similar to the book-create.component.ts and book-create.component.html files respectively. For the html file, I created a form to accept the updated book info. In the class file, the form was initially populated with the "old" book info using the api getBook service and the updated values were applied using setValue. Both of the getBook and setValue was done in ngOnInit. Finally, there was an additional method onFormSubmit which uses the api updateBook service to update these values in the database. The book.js and html portions were easy. I only had a little trouble with the ts file portion.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP7/Documentation/route.png"/><br/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP7/Documentation/html.png"/><br/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP7/Documentation/ts.png"/><br/>

The following are some screenshots showing that update button works.

<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP7/Documentation/edit1.png"/><br/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP7/Documentation/edit2.png"/><br/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP7/Documentation/edit3.png"/><br/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP7/Documentation/edit4.png"/><br/>
<img src="https://github.com/boroshs/WebMobile_ICPs/blob/master/Fall2020_Web/Web_ICP7/Documentation/edit5.png"/><br/>