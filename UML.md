**UML Descriptions**

**Book:**\
Book object has all the descriptive information on a given book. 
* can add users to a waitlist for the book 
* can lend book to the next person in the waitlist for the book
* created by a ISBN photo

_Aggregations:_ Borrower object \
_Compositions:_ Owner object

\
**Borrower:**\
Borrower object has all the requests and borrowed books from a given user
* can request a book from another user
* can return a book to an user

_Extends:_ User object

\
**Location:**\
Location object gives information on where to meet up with a user
* No methods

_Aggregations:_ Request object

\
**Message:**\
Message objects has the message from the user and when it was sent
* holds the inputed message

_Compositions:_ MessagingSystem object

\
**MessagingSystem:**\
MessagingSystem object controls when a message is sent and updates for new ones
* sends the message object 
* checks for new messages from other users

_Aggregations:_ User object

\
**Notification:**\
Notification object notifies users on any new requests, messages, waitlist updates, etc and if it was read
* creates nofications when it needs to
* able to delete a nofitications
* sends nofications to specific users

_Aggregations:_ User object

\
**Owner:**\
Owner object holds all the books the user owns and which one are requested
* able to lend books to users

_Extends:_ User object

\
**Request:**\
Request object details a borrower requesting a certain book from its owner and where to meet with location
* sends a nofication to the borrower from the owner

_Aggregations:_ Book object 

\
**User:**\
User object details all information needed by a user 
* be able to have a user login with the correct username and password combination
* allows user to change their username
* allows user to change their password
* allows user to update their contact information

_No outogoing relationships to objects_

\
**Waitlist:**\
Waitlist object holds a queue of users requesting the book
* has the next user in queue ready
* able to add user to the queue
* notifies the next user in queue when the book has become available

_Associations:_ Nofication object\
_Compositions:_ Book object

\
**UML Diagram from Part 3:**
[[images/C301 OneBook UML (1).png]]

**UML Diagram from Part 4:**
[[images/C301 OneBook UML (2).png]] 