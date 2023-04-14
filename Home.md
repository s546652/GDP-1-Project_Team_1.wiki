## Welcome to the GDP-1-Project_Team_1 wiki!

### Team Details
|Name               |  SId       | Role                 |
|-------------------|------------|----------------------|
|Roshni Gagenapally | S546652    | UI and Functionality |
|Madhuri Nagulapally| S547043    | Database and E-pass  | 
|Naveen Gundu       | S546960    | Payment and E-pass   | 
|Rajitha Bandaru    | S546904    | Database and Testing |
|Sreyas Mallypally  | S546761    | Functionality and UI |

#### Internal Discussion

> Currently, we are thinking of using IOS for the core.

> As we are still figuring out the implementation, we have yet to divide the work into user stories and set up the milestones.

> Our current goal is to get permission for the calendar and split the work among us. 

> We also need to find the best possible way to make a payment and generate a QR code for the e-pass.

##### 8/29/2022

We have written a mail for publications department regarding the access to events calendar.  
http://calendar.nwmissouri.edu/. We see that all the events information is published in the site. So, our thought is to extend the functionality by allowing the students to register for events.

As an alternate we are looking for ways in which we can pull the information from official calendar. One of the way is web scrapping which scraps the data from the site dynamically. And for updating it on the a periodic base we were searching for different ways. 

##### 9/7/2022

Had a meeting Publications team member and got to know that the calendar does not have any API. They generally login to account create events manually and publish on the required home page. 

##### 08/31/2022 

we got a response from the publications department asking for more details. I replied to the mail with more details like the page information which we are trying to access and provided them with the link of it and asked if there is a chance we can have a in-person meeting.

Researched on some websites on searching for a good payment gateway, which are nearly close to our requirements. Even though we have a lot of options we are still looking for the best possible payment solution. In that discussion we hit an idea to know about apple pay, as we are working on IOS we thought it might help us with all the necessity. In general for payment methods, we have options like payment gateway, the third party user and apple pay. Among all these we felt using apple pay would be easy and feasible in IOS application, but we are yet to decide what application to be used 

We started to look for a compatible database for the iOS app and for saving QR codes in the Database. Planning to use SQLite built-in database, if the schema complexity is less.  Gathering more information on How to Use SQLite to Manage Data in iOS Apps and working on required tables for the data and deriving Entity-Relationships for the same. We as a team are working on the prototype of the project. 

In our today's discussion sir mentioned about creating project in the GitHub, so we were looking around it and trying. We are trying to update it with our tasks so that we can monitor and then cross check with professor if we are doing it correctly or not.

##### 9/2/2022

Today we thought of doing the different views for our application. We am going to come up with different page views for the home page and would like to start our development from the UI as we are planning to do an IOS application.

As part of the application development we are planning to design a user flexible app as per the client requirements. For that we have decided to meet and develop a prototype which is user friendly by achieving client satisfaction.

We are trying to figure out the flow of the project and also we created an abstract flow chart. As we were discussing our project with the client he suggested us not to use a guest table but instead use a common table named attendee.

Though we have finally opted apple pay to work on, we still want to explore more about this feature. So started looking into the needful requirements for adding apple pay in our application. The very first thing we have to do is to create an our own unique merchant ID through which we can able to make the transactions successful.

We have derived tables(Student table, Guest Table, Events table and Payment table) and their relationship, and we have a few changes within the tables and their ER diagrams. After the discussion, we are making Student and Guest Table one by naming Attendees, as most of the attributes in both are the same.

##### 9/7/2022

Had meeting with publications department regarding calendar permissions and API. They said that they don't have any API. So, we are left with the option web scrapping. Started working on it and checking possibilities whether it is allowed or not. 
Also, from our meeting we understood that the publications team has kind of admin logins by which they can create events and post it to the respective departments home page.

Looking into the complete process of using apple pay. and figured out how to create merchant ID and other details.

##### 09/12/2022

We got some incites from the client meeting we had. We demonstrated the prototype and then discussed about web scraping for fetching the data from the website.

##### 09/14/2022

Researched on web scraping using swift so that we can maintain everything in on place. Used NSURL to do web scrapping, as a result I got the entire data embedded  with html tags. Since we have the href for the event details and extra information on the page, I am looking ways to implement it.


As we thought we can implement apple pay for payment processing and started working on it, we came to know that it is just a wallet but not a payment processor. To sell online tickets we need to integrate a third party payment gateway along with apple pay if necessary. 

Apple is providing an In-App purchase for processing payments for digital products, which is expecting some cut like percentage upon each payment transaction. This has become an unexpected challenging for us to continue with apple pay. So looking for a third-party payment processing gateway which is free.


##### 09/30/2022

As per the team discussion, prepared a PPT for the workshop and tried to note down all the points we learnt from the start of the project.Worked on presentation for workshop and got to know different technologies.


##### 10/14/2022

As per the suggestions tried ti implement apple pay, as it is asking money for a developer account we are working on the dummy payment gateway if there is any that can satisfy our payment requirements in our app.

##### 11/04/2022

As per professor guidance, we tried to connect our application with AWS-RDS and one of its supported Database. We are working on MySQL. I was able to create instance in AWS-RDS database and gave it public access, so that we can hit it from our application. Also trying to update ReadMe file. Our goals for next week are to input data directly using web scraping and then representing the fetched data in a table view in the Events List Page. On click of any event in the table we are going to navigate it to its details page along with dummy checkout functionality setup.
Worked on Signup and Login Page, need to do validation actions in all the pages which is pending and will be done by next week. Features like color change on changing the text is added.

##### 11/11/2022

We were successfully in creating connection between AWS-RDS and our application, also started working on the data retrieved from the web-scraping to represent it as an table format with all the list of events.This we were preparing PPT for our mid terms presentation. Tried and succeeded in implementing shake animation to 2 text fields in the payment view controller.

##### 11/18/2022

To make the UI better started working on a new project and including all the functionalities and features implemented in the previous one. We are successful in displaying the data in table format and making CURD operations using MySQL in the local database. We tried to connect to AWS RDS but we were facing an issue: ***Packets out of order***. So have to figure out what is the database name in the instance and also with the professor's advice we are going to do research on BackForApps.

##### 11/25/2022

Continued to work on different page's UI and included a few animations and tried to implement some features that are required. Trying to do the CRUD operations on MySQL locally. Trying to find AWS-RDS. Figuring out the database name in the instance that we created so that we can use it in the ***connection.use***. 

***Server Killing*** Figuring out how to do server killing for API. But since couldn't figure it out, we are researching EC2. We are researching how to use backForAPP.
test

##### 01/22/2023

Started working on the left over implementations. Decided to use firebase for database and all the CRUD operations needs to be implemented. 

Tried to work with EC2 to host and pull events app project data. Even though its showing free for 12 months, it charged us. So, decided to go with an alternate option.

Another option to handle data is maintaining 2 servers. So, that while updating data we can kill the first server and replace it with the second server. After updating the data we can replace the server.

Another best way discussed among the group members and suggested by the professor is killing the server and updating data. There is no exact solution for killing localhost using python. We are looking into multithreading concept and searching ways.

After creating a project EventsUp in firebase, added other members so that anyone can access the database. We are trying to implement CURD operations.

Tried integrating firebase with swift and faced problems with it, working on them to fix and solve the issues.

##### 01/27/2023
Trying to implement bucket list in our application. Started working on UI to implement this feature.

Working on pending update and delete functions and working on UI.

Planned to work with PayPal implementation, if it might help us in payment transactions if necessary.

As of now created PayPal link "https://paypal.me/Naveen296" to use in our project.

Watched videos on firebase and worked on its operations for the user registration page.

Planned to work along with Naveen on new UI pages.


##### 02/03/2023
Decided to build new pages from scratch and develop UI in every page. Required text fields and buttons in Payment Page, in home page UIImage view and buttons are added for a scroll view of images.

As part of UI development started working on all view controllers and required fields are also included in all the pages. The aim is to shift all the functionality to the newly developed pages.


##### 02/10/2023
Worked on UI development. In this I have covered adding required view controllers and added required images as background and text fields are also added in each page as required.

Learning how to create pages and add required text fields, buttons in the pages.
Added alert button for the login page after successful login.

##### 02/17/2023
Working on implementing alerts in the project wherever they are required.

##### 03/24/2023
Added new animation in signup page, added subtitle for the events in the event list page. Have to work on collection views and deletion of events from the wishlist in the next sprint.


##### 03/31/2023
Have to work on Auto layout, need to fix collection views as we are experiencing some issues, implemented sounds successfully using AVAudioPlayer. Need to work more on UI.


##### 04/07/2023
Had implemented required set of code for collection views but it is not working as required. Need to work on that to finish it by next sprint.
Auto layout is not working properly in all the pages, need to change the design and make it possible in all the pages that are involved in the project. Along with this need to work on Lottie Animations.


##### 04/014/2023
Continued to implement sounds in the app, also included a sound by clicking a cell in the table view. Also implemented Collection view in home page but facing an issue with unusual behavior with the collection views while scrolling.
