# SPA or Traditional or Mix
Our web application will be developed as a traditional application (MPA) where the browser will load entirely new pages. This will create a logical flow between the different views of the web application and will allow for easy queries and navigation (see Profile in URLS) where each page is based on a specific keyword. We are primarily using Django for the development of the application which is a Python traditional-based web application framework.

# URLs to be Implemented
* Login: [http://www.workhuntr.com/login](https://github.com/SCCapstone/GiantNerds/blob/master/Login.png)
* Forgot Password: [http://www.workhuntr.com/forgot_password](https://github.com/SCCapstone/GiantNerds/blob/master/Forgot%20Password.png)
* Create Account: [http://www.workhuntr.com/create_account](https://github.com/SCCapstone/GiantNerds/blob/master/Create%20Account.png)
* Dashboard: [http://www.workhuntr.com/dashboard](https://github.com/SCCapstone/GiantNerds/blob/master/Dashboard.png)
* Current Listings: [http://www.workhuntr.com/current_listings](https://github.com/SCCapstone/GiantNerds/blob/master/Current%20Jobs.png)
  - /search?q=<query\>
    - <query\>: Can be a string of characters or hex code for special characters
* Create Listings: [http://www.workhuntr.com/create_listings](https://github.com/SCCapstone/GiantNerds/blob/master/Create%20Listing.png)
* Modify Listings: [http://www.workhuntr.com/modify_listings](https://github.com/SCCapstone/GiantNerds/blob/master/Modify%20Listing.png)
  - /<project_name>: Display the modify listing screen for the project matching the given project name
* Payment: [http://www.workhuntr.com/payment](https://github.com/SCCapstone/GiantNerds/blob/master/Payment.png)
  - /<project_name>: Display the payment screen for the project matching the given project name
* Inbox: [http://www.workhuntr.com/inbox](https://github.com/SCCapstone/GiantNerds/blob/master/Inbox.png)
  - /search?q=<query\>: Query the inbox
    - <query\>: Can be a string of characters (including digits) or hex code for special characters
* Progress Tracker: [http://www.workhuntr.com/progress_tracker](https://github.com/SCCapstone/GiantNerds/blob/master/Progress%20Tracker.png)
  - /<project_name>: Display the progress tracker for the project matching the given project name
* Profile: [http://www.workhuntr.com/profile](https://github.com/SCCapstone/GiantNerds/blob/master/Profile.png)
  - /<username\>: Display the profile of the user matching the given username
  - /<username\>/<comments\>: Display the comments left by previous employers of the user matching the username
  - /search?q=<query\>: Search for another user's profile
      - <query\>: Can be a string of characters (including digits) or hex code for special characters matching the username of the user's profile being searched for
* Edit Profile: [http://www.workhuntr.com/edit_profile](https://github.com/SCCapstone/GiantNerds/blob/master/EditProfile.png)
  - /<username\>: Display the edit profile screen for the user matching the given username

# Views
* Navigation Bar (Header)
  - Visual as a top bar for all views in webpage
* [Login](https://github.com/SCCapstone/GiantNerds/blob/master/Login.png) Page
  - User uses authentication to access their personal profile and projects, this will grant them more access to more content like listing and profiles
  - Access to more content on the navigation bar that won't automatically 
  - Can link to forgot password and create account view
* [Forgot Password](https://github.com/SCCapstone/GiantNerds/blob/master/Forgot%20Password.png) Page
  - User enter email to go through a email confirmation progress to access their account
* [Create Account](https://github.com/SCCapstone/GiantNerds/blob/master/Create%20Account.png) Page
  - User enter information that will be use to gather all their personal projects and information when needed
* [Dashboard](https://github.com/SCCapstone/GiantNerds/blob/master/Dashboard.png) Page (Menu)
  - Link to profile, inbox, current jobs, and progress tracker views
* [Current Listings](https://github.com/SCCapstone/GiantNerds/blob/master/Current%20Jobs.png) Page
  - Hunted view
    - List of projects that the user is currently working on
  - Project description view
    - Link to Progress Tracker view
  - Hunting view
    - List of projects that was posted by the user
    - Link to Modify Listings view 
  - Completed view
    - List of projects completed 
* [Create Listings](https://github.com/SCCapstone/GiantNerds/blob/master/Create%20Listing.png) Page
  - Fill require information to be publish for people to search 
* [Modify Listings](https://github.com/SCCapstone/GiantNerds/blob/master/Modify%20Listing.png) Page
  - Replace information that was previously enter to be update in the public listing
* [Payment](https://github.com/SCCapstone/GiantNerds/blob/master/Payment.png) Page
  - Payment information view
    - Card information required
  - Save payment view
    - List of saved and past card method that can be used again
  - Invoice view
    - Summary of what being charge with subtotal and tax included
* [Inbox](https://github.com/SCCapstone/GiantNerds/blob/master/Inbox.png) Page
  - Overall Message view
    - listed view of all messages between the user and others
  - Individual message view
    - history of message between user and there individual conversation with other user
* [Progress Tracker](https://github.com/SCCapstone/GiantNerds/blob/master/Progress%20Tracker.png) Page
  - Current project tracker will a content of a bar that begin to be fill with green when progress has been logged
* [Profile](https://github.com/SCCapstone/GiantNerds/blob/master/Profile.png) Page
  - Profile Picture View
  - Demographic Information View
  - Work History View
  - Rating View
* [Edit Profile](https://github.com/SCCapstone/GiantNerds/blob/master/EditProfile.png) Page
  - Fill-in new information on previously provided information to be updated for the others to see

# Database Schema (click [here](https://github.com/SCCapstone/GiantNerds/blob/master/database_schema.txt) for example CREATE TABLE commands)

### Users (click  here for example table)
* Title: The user's title (Mr., Mrs., Ms., etc.)
* Gender: The user's gender (male, female, other, prefer not to say)
* First Name: The user's first name
* Last Name: The user's last name
* Birthdate: The user's birthdate
* Company: The user's current company or "unemployed"
* Email Address: The user's email address
* Username: The user's unique username
* Password: The user's hashed password
* Profile Tags: The user's skills
* Education: The user's current education level
* Location: The user's location
* Work History: The user's work history
* Rating: The user's current rating from previous employers
* Resume URL: The link to the user's resume hosted on Google Drive, Dropbox, etc.
* Work Sample URL: The link to the user's sample work hosted on GitHub, Google Drive, Dropbox, etc.
* Privacy: The user's current privacy setting of their profile (public or private)
* Employer Comments: The comments left by previous employers of the user
* Profile Image URL: The link to the user's current profile image

### Listings (click here for example table)
* Listing ID: The unique ID of the listing
* Hunter Username: The username of the user who is working on the project
* Huntee Username: The username of the user who is looking for help on the project
* Listing Title: The title of the listing
* Price: The price of the listing
* Tag Field: The field tag of the listing (such as business, STEM, etc.)
* Tag Discipline: The discipline tag of the listing (such as accounting or finance for business, programming or CAD for STEM, etc.)
* Tag Skills: The skills tag of the listing (such as C++ for programming)
* Description: The description of the listing
* Completed: The status of a listing (complete or incomplete)

### Payments (click [here](https://github.com/SCCapstone/GiantNerds/blob/master/Payments_Table.PNG) for example table)
* Username: The username of the person who is paying
* Card Type: The type of card (Visa, Mastercard, American Express, or Discover)
* Card Number: The number of the card
* Name on Card: The name on the card
* Expiration Month: The month of expiration of the card
* Expiration Year: The year of expiration of the card
* CVV: The CVV of the card

### Inbox (click [here](https://github.com/SCCapstone/GiantNerds/blob/master/Inbox_Table.PNG) for example table)
* Sender Username: The username of the user who sent the message
* Receiver Username: The username of the user who received the message
* Message: The contents of the message
* Message ID: The unique identifier associated with a particular message

### Progress Tracker (click [here](https://github.com/SCCapstone/GiantNerds/blob/master/Progress_Tracker_Table.PNG) for example table)
* Listing ID: The unique ID of the listing (same as in Listings)
* Current Overall Progress: The current overall work progress of the listing in percent
* Milestone Names: The list of milestones associated with a project (agreed upon between hunter and huntee)
* Milestone Name: The current milestone being progressed on
* Current Milestone Progress: The current progress on the milestone for the listing in percent
* Last Updated Date: The date the progress tracker was last updated

# Common Queries
* Get Hashed Password: SELECT Password FROM Users WHERE <Provided_Username\>=Username;
* Get Email Address: SELECT Username, Password FROM Users WHERE <Provided_Email_Address\>=Email_Address;
* Ensure Username Does Not Exist: SELECT CASE WHEN EXISTS (SELECT * FROM USER WHERE Username = <Provided_Username\>) THEN CAST(1 AS BIT) ELSE CAST(0 AS BIT);
* Get All Hunted Listings: SELECT * FROM Listings WHERE <Logged_In_Username\>=Hunter_Username;
* Get All Hunting Listings: SELECT * FROM Listings WHERE <Logged_In_Username\>=Huntee_Username;
* Get All Completed Listings: SELECT * FROM Listings WHERE <Logged_In_Username\>=Huntee_Username AND Completed=TRUE;
* Add New Listing: INSERT INTO Listings VALUES (<Listing_ID\>, <Hunter_Username\>, <Huntee_Username\>, <Listing_Title\>, <Price\>, <Tag_Field\>, <Tag_Discipline\>, <Tag_Skills\>, <Description\>, <Completed\>);
* Delete A Listing: DELETE FROM Listing WHERE Listing_ID=<Provided_Listing_ID\>;
* Add a New Payment Method: INSERT INTO Payments VALUES (<Username\>, <Card_Type\>, <Card_Number\>, <Name_On_Card\>, <Expiration_Month\>, <Expiration_Year\>, <CVV\>);
* Get All Saved Payment Methods: SELECT * FROM Payments WHERE <Logged_In_Username\>=Username;
* Get Title of Completed Listing: SELECT Title FROM Listings WHERE <Provided_Listing_ID\>=Listing_ID AND Completed=True;
* Get Price of Completed Listing: SELECT Price FROM Listings WHERE <Provided_Listing_ID\>=Listing_ID AND Completed=True;
* Get Description of Completed Listing: SELECT Description FROM Listings WHERE <Provided_Listing_ID\>=Listing_ID AND Completed=True;
* Get Sender of a Message: SELECT Sender_Username FROM Inbox WHERE <Logged_In_Username\>=Receiver_Username;
* Get Contents of a Message: SELECT Message FROM Inbox WHERE <Logged_In_Username\>=Receiver_Username;
* Get All Current Projects (Hunter Side): SELECT * FROM Listings WHERE <Logged_In_Username\>=Hunter_Username;
* Get Current Overall Progress of Project: SELECT Current_Overall_Progress FROM Progress_Tracker WHERE <Provided_Listing_Title\> IN (SELECT Listing_Title FROM Listings);
* Get Last Updated Date: SELECT Last_Updated_Date FROM Progress_Tracker WHERE <Provided_Listing_ID\> IN (SELECT Listing_ID FROM Listings);
* Get Profile Picture URL: SELECT Profile_Picture_URL FROM Users WHERE <Provided_Username>=Username;