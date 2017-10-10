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
   ## 2.4 Constraints      
   ## 2.5 Assumptions 
# 3. Specific Requirements     
 ##  3.1 Interface Requirements       
   ###   3.1.1 User Interfaces     
   ### 3.1.2 Software Interfaces     
   ### 3.1.3 Communication interfaces    
  ## 3.2 Functional Requirements     
   ## 3.3 Software Attributes 


App Features 
* User Account and Login 
* User Controlled Groups
* Payment Tracking
* Payment Reminder
* In-app User Chat
* Secured Payment Methods (Encryption)