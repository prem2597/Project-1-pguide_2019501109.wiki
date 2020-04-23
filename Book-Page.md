
## When users click on a book from the results of the search page, they should be taken to a book page, with details about the book: its title, author, publication year, ISBN number, and any reviews that users have left for the book on your website.

***

***


### Information

***

After the implementation of the search box. When a user tries to search any of the books either by its author-name or Isbn or title it should display all the data that matches the search. After that, if a user clicks on any of the resulted searches then immediately my book details page should be displayed which should contain Isbn number, book title, author, reviews count, reviews, and the published year.

### Plan of action 

***
when the user clicks on the book that he wants to see. Then immediately based on the Isbn number of that book I will write the query to filter that book from the database (but for this the person who is working on search should make the id as Isbn number). My book page layout will contain the book image on the left side of the page where I can retrieve that image from the good reads API. It is a small piece of code where the parameter will be Isbn number and it displays the image. My book page will also contain a dashboard where I can see my search box and the logout box on the dashboard. After that, the image will be displayed on the left side, and beside the image, book details will be displayed. Where I can retrieve all the book data from my database (While implementing search anyhow the person who is implementing search will create a table with books data). For the books table in my database, Isbn number will be the primary key and after the user clicks on the book based on the Isbn I will write a small query to retrieve the book details from the database. I can even display the global rating and number of reviews from the Goodreads API where Isbn will be the parameter for that request. After displaying all this data now at the bottom I will provide one-button either to edit the review of the user if the review was given previously or to add a review to the book if it is not given by the user previously.

### Layout 

***
![](https://user-images.githubusercontent.com/55681132/80054214-3ca1f380-853c-11ea-8c39-501edeca9a06.png)

### Technical Requirements

***

**Programming Languages:**
* Python
* HTML
* JSON
* CSS
* SQL

**FrameWorks:**
* Python flask
* Goodreads API
* PostgreSQL

### Functional Requirements

***
* If the user had already reviewed the book then he/she should only be able to edit the review but can't add a new review. Only one review should be allowed.

* Once the user sends the request to get to the book Details Page, it will be redirected to the URI /Nameofthebook. If the book has a review already given by the user then it will be retrieved from the database and displayed to the user with an option to Edit the Review. 

### Testing

***
Unit Testing