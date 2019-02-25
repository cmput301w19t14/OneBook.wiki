**UML Descriptions**

Book: 
Book object has all the descriptive information on a given book. 
* can add users to a waitlist for the book 
* can lend book to the next person in the waitlist for the book
* created by a ISBN photo

_Associations:_ Borrower object
_Compositions:_ Owner object


Borrower:
Borrower object has all the requests and borrowed books from a given user
* can request a book from another user
* can return a book to an user

_Extends:_ User object


Location:
Location object
