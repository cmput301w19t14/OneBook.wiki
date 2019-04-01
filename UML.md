**UML Descriptions**

**Main Diagram**\
**Book:**\
Book object has all the descriptive information on a given book. 
* Able to initiate, accept, and complete requests
* Able to initiate, accept, and complete returns
* find, update, and delete books in Firebase
* update waitlist queue and check who can request the book

_Compositions:_ User object

\
**Chat:**\
Chat object has a message from a sender(the user) to a receiver
* holds the inputted message from the right sender and receiver

_Compositions:_ MessagingChatList object\
_Aggregations:_ Notification object\
_Associations:_ User object

\
**Location:**\
Location object gives information on where to meet up with a user
* holds the location selected by the owner or borrower

_Aggregations:_ Request object

\
**MessagingChatList:**\
MessagingSystem object controls when a conversation exists between two users
* sends the message object 
* checks for new messages from other users

_Associations:_ User object

\
**Notification:**\
Notification object notifies users on any new requests, messages, waitlist updates, etc and if it was read
* creates notifications when it needs to
* sends notifications to specific users
* able to delete a notifications
* delete all notifications a user has
* deletes a location request 

_Aggregations:_ User object

\
**Request:**\
Request object details a borrower requesting a certain book from its owner 
* sends a notification to the borrower from the owner
* awaits a scan from borrower and owner

_Aggregations:_ Book object, User object

\
**User:**\
User object details all information needed by a user 
* be able to have a user login with the correct username and password combination
* allows user to change their username
* allows user to change their password
* allows user to update their contact information

* methods for updating the database when user information is changed

_No outgoing relationships to objects_

\
**Adapters**\
**BookAdapter:**\
BookAdapter object helps with getting a book's information
* gets the number of books a user has
* has methods to handle displaying the book data on the view 

_Extends:_ RecyclerView.Adapter object

\
**Global class use (Associated with all classes)**\
**Globals:**\
Global object grabs the data from Firebase
* initializes Firebase utility to help handle data
* grabs an instance of the data from Firebase

\
**FirebaseUtil:**\
FirebaseUtil object handles any data from Firebase
* can grab books that were requested by a user
* can grab all books the user has
* can check if a user has no books requested or owned
\
**UML Diagram from Part 3:**
[[images/C301 OneBook UML (1).png]]
**UML Diagram from Part 4:**
[[images/C301 OneBook UML (2).png]] 
**UML Diagram from Part 5:**
[[images/C301 OneBook UML (3).png]] 

