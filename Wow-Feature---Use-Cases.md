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


### Participating Actors


### Goals

### Triggers 

### Pre-Condition


### Post-Condition


### Basic Flow


### Alternate Flow


### Exceptions


### Qualities


