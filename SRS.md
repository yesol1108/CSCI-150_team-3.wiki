# 1. Introduction  

   This following parts of this section will provide an overview of the contents of this document.    
     
   ## 1.1 Purpose  
This wiki will provide a detailed description of the project _LoanApp_, along with its design and management process. It will explain the purpose of the application and what it consists of. The following parts will describe the basics of the project and a more detailed description of the project will be broken down in upcoming sections.  

  ## 1.2 Scope  
_LoanApp_ is a mobile (android native) application that allows users to create groups with other trusted users. People in the group will be allowed to contribute money to other users in the group while keeping track of payment increments. Users receiving the payments will be able to keep track of which users payed what amount of sum so that they will be able to appropriately return the payments. The current emphasis for the app will be on Android operating systems with future compatibility on iOS devices.

   Users can create groups and generate transactions between their self and other users in their group. The app will support encrypted payments and user login to ensure user identity is secured. The application administration will enforce user authentication on payment accounts and identity upon creation of an account. Besides providing a smooth and easy platform for users to transfer loans between one another, the app also focuses on providing protection for enhanced user privacy.

   ## 1.3 Overview     
The upcoming two sections of this document will cover much of the application requirements. The second section will provide a thorough description of the project approach. It will serve as an overview for the project. The third section for the wiki will discuss application requirements and interfaces. It will offer a detailed description of the app functionality and expectations along with the actual implemented design and interface.

# 2. Overall Description    
This section provides an overview of the entire application. Interaction with other systems and servers will be explained in this portion along with basic functionality. 
 ## 2.1 Product Perspective     
The mobile application itself will be used to manage loan groups and complete user-to-user transactions. 
   ## 2.2 Product Functions   
The users will be able to create groups adding other users by their unique usernames. Group managers will be able to create groups with as many other users in it as they want. Requested users will be asked if they want to join the group. If yes, they will be added.

As the group is created, the group manager will be able to set up a sum for their requested loan. The loan will be broken down equally into payments among each user. The application will display user payments over a 30 day segment breakdown. 
   ## 2.3 User Characteristics 
There will be two types of users interacting with the system - the application users and administrators. The application users will only be able to communication with the front-end of the user interface. They will be able to create their groups, manage them, and complete transactions. They will be able to manage payment breakdowns as well.

The system administrators will be able to manage the system as a whole to maintain it but they will not have access to any of the user's personal information or their completed transactions. 
  
# 3. Specific Requirements     
 ##  3.1 Interface Requirements       
   ###   3.1.1 User Interfaces     
   ### 3.1.2 Software Interfaces     
   ### 3.1.3 Communication interfaces    
  ## 3.2 Functional Requirements  
### _3.2.1 FR1 - Downloading the Application_ 
### DESC: The user shall be able to download the application through play store or another android supporting app store. The application is a native android app and shall be free for the user to download and install.
### DEP: NONE
### _3.2.2 FR2 - Updating the Application_
### DESC: The user can also check for updates from the app store or allow automatic updates every time a new version is released. 
### DEP: FR1
### _3.2.3 FR3 User Registration - Mobile Application_ 
### DESC: Once the user downloads the application, they shall be able to register and create an account using their email and password. If the user chooses to register by number, they shall receive a confirmation number to their number.
### DEP: FR1
### _3.2.4 FR4 User Login - Mobile Application_
### DESC: If the user has a valid account with the application, they shall be able to log in. The user's information will be stored for future logins. 
### DEP: FR1, FR3
### _3.2.5 FR5 Retrieve Password_
### DESC: If the user has an account and forgets their password, they shall receive an email containing a link with it.
### DEP: FR3
### _3.2.6 FR6 Mobile Application - Manage Groups_
### DESC: The first page of the application displayed to the users shall be a page for group managements. There are two tabs, one labeled "Created Groups" and the other labeled "Joined Groups".
### DEP: FR4
### _3.2.7 FR7 Mobile Application - Create Groups_
### DESC: In the "Created Groups" tab, users shall be able to create their own groups where they will be assigned as the group manager of that group. Users shall be able to add other users to the group by looking them up by username or number. Once the group is officially created with its members, the group manager should no longer be able to add other users. This tab will also list the groups the user has created. 
### DEP: FR6
### _3.2.8 FR8 Mobile Application - Join Groups_
### DESC: In the "Joined Groups" tab, users shall be able to view and manage groups they have been added to. They shall receive a confirmation code when added to a group, prompting them to join. 
### DEP: FR6, FR7
### 3.2.9 FR9 Mobile Application - Payment Transfers
### DESC: The users shall complete transactions using a built-in PayPal transaction service. Users can complete transactions by sending to the user's unique PayPal username. 
   ## 3.3 Software Attributes 


