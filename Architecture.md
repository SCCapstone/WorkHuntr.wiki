# SPA or Traditional or Mix
Our web application will be developed as a multipage application. 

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
* Navigation Bar
* [Login](https://github.com/SCCapstone/GiantNerds/blob/master/Login.png) Page
* [Forgot Password](https://github.com/SCCapstone/GiantNerds/blob/master/Forgot%20Password.png) Page
* [Create Account](https://github.com/SCCapstone/GiantNerds/blob/master/Create%20Account.png) Page
* Dashboard Page
* Current Listings Page
* Create Listings Page
* Modify Listings Page
* Payment Page
* Inbox Page
* Progress Tracker Page
* Profile Page
* Edit Profile Page

## Users (click  here for table)
* Title: The user's title (Mr., Mrs., Ms.)
* Gender: The user's gender (male, female, other, prefer not to say)
* First Name: The user's first name
* Last Name: The user's last name
* Birthdate: The user's birthdate
* Company: The user's current company or "unemployed"
* Username: The user's username
* Password: The user's hashed password
* Profile Tag One: The
* Profile Tag Two: The
* Profile Tag Three: The
* Profile Tag Four: The
* Profile Tag Five: The
* Profile Tag Six: The
* Education: The user's current education level
* Location: The user's location
* Work History: The user's work history
* Rating: The user's current rating from previous employers
* Resume URL: The link to the user's resume hosted on Google Drive, Dropbox, etc.
* Work Sample URL: The link to the user's sample work hosted on GitHub, Google Drive, Dropbox, etc.
* Privacy: The user's current privacy setting of their profile (public or private)
* Employer Comments: The comments left by previous employers of the user
* Profile Image URL: The link to the user's current profile image

## Listings (click here for table)
* Listing ID:
* Hunter ID:
* Huntee ID:
* Listing Title:
* Tag One:
* Tag Two:
* Tag Three:
* Description:

## Payment (click here for table)
* Username: The username of the person who is 
* Card Type: The type of card (Visa, Mastercard, American Express, or Discover)
* Card Number: The number of the card
* Name on Card: The name on the card
* Expiration Month: The month of expiration of the card
* Expiration Year: The year of expiration of the card
* CVV: The CVV of the card

## Inbox (click here for table)

## ProgressTracker (click here for table)

# Database Schema
[DatabaseSchema](https://github.com/SCCapstone/GiantNerds/blob/master/DatabseSchema.txt)

# Common Queries (click here for table)
CREATE TABLE UserAccount(
	Title VARCHAR(4),
	Sex VARCHAR(20) NOT NULL,
	First_Name VARCHAR(20) NOT NULL,
	Last_Name VARCHAR(20) NOT NULL,
	Birthdate DATE NOT NULL,
	Company VARCHAR(40) NOT NULL,
	Username VARCHAR(15) PRIMARY KEY,
	Password VARCHAR(15) NOT NULL,
	ProfileTagOne VARCHAR(20),
	ProfileTagTwo VARCHAR(20),
	ProfileTagThree VARCHAR(20),
	ProfileTagFour VARCHAR(20),
	ProfileTagFive VARCHAR(20),
	ProfileTagSix VARCHAR(20),
	Education VARCHAR(100),
	Location VARCHAR(30),
	Work_History VARCHAR(3000),
	Rating DECIMAL(2,1),
	ResumeURL VARCHAR(2048),
	WorkSampleURL VARCHAR(2048),
	Privacy BOOL,
	EmployerCommentsURL VARCHAR(2048)
	ProfileImageURL VARCHAR(2048));
	
CREATE TABLE Listings(
	ListingID INTEGER(15) PRIMARY KEY,
	HunterID VARCHAR(15),
	HunteeID VARCHAR(15),
	ListingTitle VARCHAR(20) NOT NULL,
	TagOne VARCHAR(10),
	TagTwo VARCHAR(10),
	TagThree VARCHAR(10),
	Description VARCHAR(2000) NOT NULL);

CREATE TABLE Payment(
	Username VARCHAR(15) NOT NULL,
	CardType VARCHAR(10) NOT NULL,
	CardNumber INTEGER(16) NOT NULL,
	NameOnCard VARCHAR(21) NOT NULL,
	ExpirationMonth INTEGER(2) NOT NULL,
	ExpirationYear INTEGER(2) NOT NULL,
	CVV INTEGER(4) NOT NULL,
	PRIMARY KEY (CardType, CardNumber));

CREATE TABLE Inbox(
	SenderUsername VARCHAR(15) NOT NULL,
	Message VARCHAR(2000),
	RecivUsername VARCHAR(15) NOT NULL,
	MessageID INTEGER(15) PRIMARY KEY));

CREATE TABLE ProgressTracker(
	ListingID INTEGER(12) PRIMARY KEY,
	CurrentProgress INTEGER(3) NOT NULL,
	UpdateDate DATE NOT NULL,
	MilestoneName VARCHAR(30));