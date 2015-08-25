
# MyBooks
Place to put your thoughts you learnt from books


## Intro & Goal 

Our goal is to have centralized space for keeping track of read books. Here you can maintain interesting thoughts, quotations, comments and notes you found while reading a book.

## Who's it for?

Everyday readers - people who likes reading and want to record interesting and useful thoughts

## Why build it?

1. It’s something we personally enjoy using
2. When reading you find some quotations you don't want to forget
3. Sometimes you are inspired about your personal ideas and need space to collect it
4. Actively reading, write down your reviews about the subject

## What is it?  

###Overview

It is responsive web application to be able from any device to write down notes as quick as possible.

It shall consist of next parts:
* Authentication - to be able to register itself, login into the portal and logoff. In case of forgetting password it shall support generation new password which will be send to the mail.
* Maintain contents - create, view, update and delete record about the book. Also for book it shall support creating, viewing, updating and deleting notes.
* Profile - reader shall be able to view and update its profile data.
* Administrate readers - Admin type of users shall be able to maintain users in the system by being able to update and delete their profile data.

### User Types

* Readers - people that have registered and can maintain their data about read books.
* Admins - apart of functionalities which has reader is haa ability to administrate other users.

### Features

#### 1 Home Page

**1.1 Home Page (user logged out)** - shows Login and Registration links in the main menu with welcome message in the body

**1.2 Home Page (user logged in)** - shows Books, My Profile, Log Out links in the main menu with welcome message for the logged user in the body. That shall be the content throughout the application. In the case of Admin, it shall have an extra link named Admin.

#### 2 Authentication Part

**2.1 Login Page** - for authentication with credentials obtained with self registration. 

* Inputs: Username, Password and Remember Me fields. 
* Link: Forgotten Password

**2.2 Registration Page** - for introducing data about user.
* Inputs: First Name, Last Name, Username, Email, Password, Confirm Password
* Actions: Save, Reset

**2.3 Log Out** - for logged user in the main menu last link is Logout link to execute logout action and take to the home page.

**2.4 Forgotten Password Page** - link for this page is on Login Page below field for user credentials. Clicking on the Send button the system will randomly generate a password and send it to the user's email.
* Input: Email
* Action: Send

#### 3 Books' data manipulation

**3.1 List of Read Books** - Displays list of read book. It shall be pageable. Clicking on Books link from the main menu shall lead to this page.
* Display table with columns: Title, Author

**3.2 View an Entry for a Read Book** - Displays the data for the read book. Selecting a book for the list of read books shall lead to this page.

* Buttons:

Edit Book – clicking on the button shall lead to edit book form

Delete Book – action for deleting the entry for the book and all its notes.

New Note – shall lead us to create a new note for the book

* Fields of the read book:

Title – book title

Author – author of the book

URL – an URL of the site which contains more information about the book 

Genre – genre of the read book.

Start Reading Date – the date when user started to read the book

End Reading Date – the date when user started to read the book

Review – user's opinion and general note about the book.

* List of notes – a list with one column contained title of a note.


**3.3 Create an Entry for a Read Book**

**3.4 Edit an Entry for a Read Book**

**3.5 Delete a Book**

**3.6 View a Note**

**3.7 Edit a Note**

**3.8 Delete a Note**

**3.9 Search Content**


#### 4 Profile Part

**4.1 View own Profile**

**4.2 Edit own Profile**

#### 5 Administration Part

**5.1 List of Readers**

**5.2 Search Readers**

**5.3 View a Reader**

**5.4 Edit a Reader**

**5.5 Delete a Reader**