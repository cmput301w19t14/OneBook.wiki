In the User Stories wiki page, the development team has categorized all user stories as "essential" or "non-essential". Essential stories will be addressed in Phase 4, as they are critical for the basic functionality of the software. Non-essential stories will be addressed in Phase 5 as they are lower priority. 



## **Part 4 Tasks – Due March 11, 2019**

### Page Setup and Navigation – Complete by March 3, 2019
* Create the following base activity pages. Pages only need to include basic structure and not all functionality (ex: don’t add recycler views at this stage)
  * Notifications page with a button for the side navigation bar
  * User Profile 
  * Search Page
  * Lending page with plus button that links to View Book
  * Borrowing Page with link to search page
  * Create Navigation Bar that connects to the above pages
  * View Book Page 
  * Edit Book Page 

### User Login – Complete by March 3, 2019
* Create a register for a new account page that allows users to create an account
* Create a login page that allows users to log in with a unique username and password
* Create a database and link to log in and new user pages
* Link to Notifications page after log in
* Add the ability to log out from the account
* Show user profile with contact information (US 02.01.01)
* Display the current user information in the User Profile page 

### Book Interactions – Complete by March 10, 2019
* Edit book page
  * Create book database	
  * Blank if want to add new book. Saves information as a new book 
  * Auto fills if clicks on a book in the list of owned books and lets the owner edit the book information (US 01.06.01)
  * Add an option to delete the book from their list (US 01.07.01)
* Borrowing Page
  * Add recycler view of all books the current user is borrowing or has requested. Show the status for each book. (Won’t have filter functionality until part 5) (US 01.03.01) (US 04.02.01) (US 05.04.01) (US 06.03.01)
  * Search button that links to the search page
  * If user clicks an item in the list, bring them to the View Book page, with that book’s information filled in

* Lending Page
  * Add recycler view of all books the current user owns, showing the status for each one (US 01.03.01) (US 01.04.01)
  * If user clicks on an item in the list, bring up the view book page
  * Add a plus button that allows them to add a new book (edit book page. In future part, this will include the option for isbn scan) (US 01.01.01)

* View book page
  * Auto fill book information (book title, description, status, owner) (photo will be added in part 5) (US 01.06.01)
  * Show all requests for the specific book (only the owner can see this list) (US 04.04.01
    * Add option for owner to accept or deny requests (US 05.01.01) (US 05.02.01)
  * Add option to borrow the book (for users who do not own that book) (US 04.01.01)
    * See a written address of where to pick up or drop off the book (no map until part 5)
  * Search Book Page
    * Search based on keywords (US 03.02.01)

## **Part 5 Tasks – Due April 1, 2019**
* Ability to scan ISBN using camera rather than manually input (US 01.02.01) (US 06.01.01)
  * Scan to change book status (US 06.02.01) (US 07.01.01) (US 07.02.01)
* Show locations of meet-up locations on maps instead of an address written in text (US 09.01.01) (US 09.02.01)
* Filtering within all lists and search results (ie. by availability) (US 01.05.01) (US 03.01.01) (US 05.04.01)
* Notification Page
  * See all notifications on the home screen (requests to borrow, accepted requests) (US 04.03.01) (US 05.03.01)
  * Manually entry ISBN and do two actions:
    * If book is found: view existing book (view book page)
    * If book not found: add new book (edit book page)
* Send push notification when you get a notification in the app
* Ability for owners to add and delete pictures of books they own (US 08.01.01) (US 08.02.01) (US 08.03.01)
* WOW feature - be able to put other requesting users on a queue once one particular request has been accepted, instead of simply deleting all other requests. (US 10.01.01) (US 10.02.01)
* WOW feature – Messenger functionality so that any user can send a message to any other user. Allow users to view all of their messages and delete old messages. Notify users when they have a new message (US 11.01.01) (US 11.02.01) (US 11.03.01)
* Allow user to change their password and update their user profile (US 02.02.01)
* Allow a user to click on the profile of another user (US 02.03.01) and view their information
* Forgot your password option to reset a user’s password
* Enhance design elements and make the app more visually appealing. 


