# Waitlist

### Name
Waitlist

### Participating Actors
Borrower, Owner, Book

### Goals
Save a Borrowers position in a queue to borrow a book that is not currently available

### Triggers 
A borrower requests to borrow a book

### Pre-Condition
The desired book is not currently available to be borrowed because of one of the following:
  * The book is currently borrowed by another user
  * The book has a waitlist already
  * Multiple users requested an available book and the owner had to choose one.

### Post-Condition
The Borrower is added to the waitlist on the desired book and will receive the book when they move up to the first position in the queue

### Basic Flow
1. Borrower requests a book
1. System notifies borrower that the book is unavailable but that they will be added to the queue
1. Each time the book is returned to the owner, the borrower automatically moves up one position in the queue
1. When the borrower reaches the first spot in the queue, their request is automatically accepted.
1. System notified borrower and owner that they must meet up to exchange the book.

### Alternate Flow
* The owner can delete a person from the waitlist at any time. This will stop the flow at its current step and remove the borrower from the queue.
* The borrower can remove themselves from the waitlist at any time. This will stop the flow at its current step and remove the borrower from the queue.
* If a book is deleted, then the queue will be deleted, and the flow will stop at the current step.

### Exceptions
An owner cannot be added to the waitlist of their own book.

### Qualities
Waitlist should be updated by the system without requiring user intervention.

# Messaging System

### Name
Messenger

### Participating Actors
UserSending, UserReceiving
Note: Both actors can be an owner and/or a borrower

### Goals
UserSending sends a message viewable by UserReceiving

### Triggers 
UserSending open messenger and selects UserReceiving's username

### Pre-Condition
* UserSending knows the UserReceiving's username and the message they are going to send

* A chat doesn't exist between UserSending and UserReceiving 

### Post-Condition
* UserReceiving will have a message from UserSending displayed in a chat shared between both users

### Basic Flow
1. Messenger opens for UserSending when selected
2. UserSending searches for UserReceiving's username 
2. UserSending selects UserReceiving's username
3. UserSending inputs their message for UserReceiving and presses send
4. System sends message to UserReceiving 
5. UserReceiving opens messenger and views message from UserSending

### Alternate Flow
* UserSending can exit out of sending a message and stops flow
* UserSending is able to delete entire chat between a user
* UserSending is able to create a new chat between a user when searching if one doesn't exist

### Exceptions
* A UserSending can't select him/herself to send a message
* A new chat can't be created with a user if one exists already

### Qualities
* Messages should be viewed from newest to oldest
* Messages are independent of a user to another user


