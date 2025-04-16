# Team 13 - Flexpass Progress Reports

Weekly progress reports for the 2024 Fall semester. Each week, copy-paste the template, then add a few bullet points for what you did that week. You can include images by putting them in the images folder, and referencing like this:


Template:
## 9/30 - 10/7
### Aravind Adusumalli
Starting the paper. Finishing up the draft and sending feedback. 

### Alex Hamilton
Finish the paper and feedback. 

### Mehreen Khan
Finish the paper and feedback. 

### Maanit Malhan
Finish the paper and feedback. Emailed ITS asking about the database. 

### Chikwendu Mgbechi
Finish the paper and feedback. Started learning ReactJS.



## 10/8 - 10/13
### As a team
We decided to make ReactJS the frontend of our project. 

### Aravind Adusumalli
Did index.html file for main webpage. Made document for color, font, and suggestions for use. Made diagram for layout of webpage.

### Alex Hamilton
Researched pros and cons of Vue.js, learned the basics of React.js

### Mehreen Khan
Researched pros and cons for ReactJS, looked into the foundation of react since it uses JavaScript, intro to JSX.

### Maanit Malhan
Created Jira. Assigned work for team members. Then worked on creating some file required structure for the website. I also created a rough draft of the home page and pushed it all to GitHub. Still have no updates from ITS. 

### Chikwendu Mgbechi
Researched pros and cons of svelte, did a few refreshers of JavaScript, learned the basics of ReactJS


## 10/14 - 10/21

### Aravind Adusumalli
Get the home page started. Base level implementation of home page. Explain what the application is and features. Started Paper.

### Alex Hamilton
 Built a rough backend using MySQL, express, and node with a simple schematic including the peoplesoft, netid, name, flex passes, and points. Included http requests of get all students and get student matching peoplesoft id. 
Made a template for the fake data algorithm to randomly create names and insert into the database. 
 
### Mehreen Khan
Finalized the Header and footer. Changed the index.css file. 

### Maanit Malhan
Updated from ITS. I started work on the Menu Page. I looked into webscrapper API for the menu data.  

### Chikwendu Mgbechi
Started populating the fake data. Min 5000 users. Schema Made. 

## 10/21 - 10/28

### Aravind Adusumalli
cleaned up the home page. I added in an image I made which is pretty cool. I filled out the survey. couldn't find paper 2 feedback.


### Alex Hamilton
Finalized the fake data and added random netids for each fake student with a default password of 'password'. Can randomly produce fake data of any size. Researched how to implement user authentication using node and express. 
 
### Mehreen Khan
Initialized development on the donation page, researched on how to incorporate components for payment/donation options and confirmation elements. 

### Maanit Malhan
Finalized the menu page design, looked into authentication page

### Chikwendu Mgbechi
Started and finished the front-end of the the reviews page, began work on the backend.

## 10/28 - 01/04

### Aravind Adusumalli
worked on front end authorization using JSON web token. will begin integration this week.

### Alex Hamilton
Added barebone request page. Currently displays the "logged" in user, which is currently the first user in the database, and can request user data from the database and display their information.
 
### Mehreen Khan
Updated donation page, incorporated components for payment/donation options and confirmation elements along with a recipient section; unsure about how to connect fake users. 

### Maanit Malhan
Worked on creating JSON web token authorization. Finished auth controller. Looked into implementation and possibly creating another database just for authentication. Fixed github node plugin issue. 

### Chikwendu Mgbechi
Finished code for the backend. Need to test front-end and backend together. Need to make a database to store review. Exploring if I could use mongodb for something like this or should just make table in existing database.

## 11/04 - 11/11

### Aravind Adusumalli
Worked on front end for flex pass history and points. also got front end of login page working.

### Alex Hamilton
Integrated and fixed the reviews API code into the server.js and api.js. Created a schema table for the reviews. Tested the get and post HTTP request API with fake reviews. Researching how to safely return students' data for the request page.

### Mehreen Khan
Replaced text input for recipient with a dropdown selection; not able to link data and display. Researched on how to process donations; backend

### Maanit Malhan
Created the database for authentication. Looked into how to link all data together and planned the architecture for the Databases. 
### Chikwendu Mgbechi

## 11/12 - 11/18

### Aravind Adusumalli

Stubbed front end and it is working as expected. cleaned up front end 

### Alex Hamilton
Built a table to handle requests and donations. Added HTTP POST for creating and accepting requests/donations and GET for getting transaction data. Attempting to connect to ledger and auth database to record transactions and only allow logged-in users to create and accept transactions. 

### Mehreen Khan
Displayed donation history fetched from the backend; used stubbed mock data to populate and display a dynamic donation history, need to connect with backend.

### Maanit Malhan
Finalized all the schemas for the ledger, authentication and student databases and added and finalized all the request logic. Everything should be ready to connect to the frontend. Need confirmation from Alex that everything is prepped as it should be. 

### Chikwendu Mgbechi
Started working on database/table for reviews. worked a bit on backend.

## 1/29 - 2/5

### Aravind Adusumalli

went through code to understand backend.
### Alex Hamilton

### Mehreen Khan
Went through backend code but on local; outdated because of fork. I researched on tokens and 2fa.

### Maanit Malhan
Merged the code bases went though the code. I started working on adding content to the landing page.

### Chikwendu Mgbechi
Worked on 2fa, worked on script to send user email about events.

## 2/5 - 2/12

### Aravind Adusumalli
completed about page (this weeks requirements).

### Alex Hamilton
Built basic functionality of the request page using stubbed/mocked frontend development. Will add the listing of current requests with pagination and will later test. 

### Mehreen Khan
Got rid of fork so it wouldn't cause errors; caused my local code to be outdated. Started brainstorming on how to make donate page and incorporate backend into it. Looked at the design elements.

### Maanit Malhan
Made the basic front-end design. Most of the code is complete. I will push it soon. Some of the design elements need to be polished before I push up the code.

### Chikwendu Mgbechi
Started work on request page front-end. Started implementing mailing to all actions that need it.

## 2/12 - 2/19

### Aravind Adusumalli
Worked on logged in web page for the site. looked up ways to improve UX.

### Alex Hamilton
Polished up request page. Created scripts to generate dummy/fake reviews, users, and requests of any size and outputted as jsons. 

### Mehreen Khan
Updated local machine for new and recent style of the site. Started working on the donate page; researched on how to incorporate it with the style of the site. Connected it to backend but we realized more functionality for donate transactions is needed in backend; transactions not going through. 

### Maanit Malhan
Started working on the header and footer design, and cleaned up extra files from the website. 

### Chikwendu Mgbechi
Continued work on page that anyone can make request from not just people logged in. Worked on resetting auth controller. Started testing request flow.


## 2/26

### Aravind:
Finished logged in page and cleaned up register page for new users for better user experience since previous one was not the best for user.

### Chikwendu Mgbechi
Both Flex pass request and points request used to be in the same table. Refactored it so they are in different tables. Refactored Request model and controllers in backend to flexpass and points being from diffrent tables.

### Mehreen Khan
Continued work on donate page,cleaned up for a better visual but nothing pushed so might need adjustments. Waiting for the push now that I know that refactoring has been done. Looked into setting up email/duo confirmations for large transactions but needed the rest of backend for donate.

### Maanit Malhan

Finished component design tested some color schemes. Will be merging all codebases this week for final rounds of testing

## 3/6

### Aravind Adusumalli
Worked on cleaning up Front end and debugging issues.
### Maanit Malhan

Made a new interactive menu page. Shows all the nutrition info and lists all items being served at each dining hall. 

### Chikwendu Mgbechi
Did some additional work on request front end.

## 3/12
### Aravind Adusumalli:
Fixed menu page header and faulty links. I also cleaned up the page for better readability and ease of user experience. Changed colors to be similar to UConn standards.

### Alex Hamilton
Fixed the dashboard page, displaying user profile and history of transactions in the form of a list, the style being similar to the home page. Currently works with test data and will add backend API calls to retrieve the transactions. 

### Maanit Malhan

Fixed minor bugs around website like being able to request negative value flexpasses. Changed what home page logged-in users see, etc. 

### Mehreen Khan:
Created api routes for specials, hall hours, and favorites but had issues when connecting it to front end. Tried implementing with dummy data

### Chikwendu Mgbechi

Didn't do alot of work this week, was occupied with test. Planning on doing a bunch over break since I will be staying on campus.

## 3/19

Spring Break

## 4/02

### Aravind Adusumalli: 

standardized the header across all pages for it to be cohesive. fixed login page, request page for better UX. Worked with Mehreen to help troubleshoot her dynamic programming issue.

### Mehreen Khan:
Added data into the logged in page to display specials, favorites, and dining hall hours. Had api but put it all in the loggedin.jsx file. Cleaned up for better display and removed pricing. The buttons direct to the actual sites; some hours displayed. 


##4/15
### Aravind: fixed error in points frontend. It was not allowing to request points. Noticed backend logic for points heavily had flexpass variables in it and relayed to team who were working backend to take a look at that to confirm. 