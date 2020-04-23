FRONT-END:
When the user wants to add a review to a particular book,the user will click on 'Add Review ' button then the user will be redirected to the review page.We will be creating a Jinja template for reviews where will retrieve an object from the books page that contains title,ISBN number,author,average rating.

SERVER-SIDE:
Firstly,We will check if the user has given any review earlier for that particular book.If the user doesn't review the book earlier,then redirected to the review page to give the review of that particular book.We will write the query in the database to check whether user has given any review to that particular book.

DATABASE MODEL:
We will store the details like title,author,ISBN number.
