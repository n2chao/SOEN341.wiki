Welcome to the SOEN341 wiki!

**Meeting #1 January 25, 2017 - 10:00am**

MAIN IDEA
Easily find people to study with

USER STORIES / FEATURES
**Login - Each user has an account. Facebook login.**
**Schedule - Enter your school schedule.**
**Study Buddy - Match with someone that wants to study the same class and show common availability.**
**Landing Page**

-------- SPRINT 1 ---------

Schedule an appointment with TA/Professor - Enter time, date, place.
Upload/Download Problem Sets - Documents, txt, PDF.
Chat forum/system - upload questions to teacher TA to be answered.	
Exercises - interactive question time in class.
Tracking Student progress

Other notes:
Study Buddy - make a note for a size of group, agreeing on a match.

AVAILABILITIES
Monday Evening - After 4?
Thursday Evening - After 5:30?

-----------------------------------------------


**Meeting #2 January 26, 2017 - 9:30am**


Touching a bit on Laravel as an option for backend
Bootstrap framework for frontend 


----------------------------------------------

**Meeting with TA #1 January 27, 2017**

Conveying idea: 
WebApp. Explanation of buddy system. Using Laravel Framework, would include database. Schedulers, landing page, appointments.

Have not yet associated tasks with any particular sprint - to plan out.

Laravel: Using PHP framework. mySQL

Goals of Project (described to TAl: 
find people to study together. 
Like “doodle” - finds times in multiple schedules when people are free to study together.
Voluntary platform.
Load schedule from Concordia site? - does concordia have an API for schedules?
TA booking time within pre-scheduled time. (They would enter their schedule and book students within that time).
Meeting with the professor - also within pre-scheduled times. Wait-list booking(students can apply for time and the prof can see how many are expecting).
Teacher can add how many students to meet per time slot.

Power Notes:
Can put all of the stories on GitHub, and then order them and assign to sprints.
Can tag issues in GitHub.
Meeting notes on GitHub Wiki
Can enter a checklist of tasks for each issue.
Using a docker to test the environment.
Laravel has HomeStand
Doodle - organizes schedules.

Due (next friday):
Login system. Database, foundation of the webapp for next friday.

----------------------------------------------

**Team meeting #3 January 31, 2017**

**1) REVISED goal of our project:**

- **Idea:** StudyBuddy is a web application that promotes e-learning, which makes students' learning process more gratifying.
It allows students to find a study buddy that wants to study for the same course. It also allows them to book an appointment with the teacher assistant(TA) or the teacher for a specific course, depending on their common availabilities.

- **Features of the website:**

*-Login with Facebook* account, without having to create an account
(perhaps, adding a **sign up** as well, since not every students have a Facebook account?)

*-Schedule matching system* : 
  - Every students enter the course they want to study for
  - Time slots availabilities
  - Students can decide if they want to study with one student only or in groups(Max 6?)
  - Students can decide if they want an online appointment or face to face meeting?
  - Embedding TeamViewer in web application: This will allow students who have physical disabilities, live far away, or have a busy schedule to seek out for help from the TA/teacher if they need to ask questions. This will make students, TA and teachers life easier, since it can be easily accessed wherever and whenever they want. 
https://www.teamviewer.com/en/help/421-how-can-i-embed-teamviewer-in-my-website


**2) Today's discussion:**
- Organize how the site will be put together.  (Design)
- Functionality and interaction of the components. (workflow).   
- Division of tasks.   
 



**3) Task division**


**4) Plan for sprint 2**

 - **Should have a working model by next sprint.**

-Login
 
FACEBOOK API
Front End Layout

Database:
- Welcome Page
- Meetings
- Free time
- Roles (Students, TA, Teacher)
- Schedule (Classes)

Matching Algorithm 

----------------------------------------------------------
Meeting Feb 2nd, 2017


In this chart, the project is broken up into the major EPICS. Each Epic is then given a difficulty level. This encompasses all of the tasks and User Stories associated with the Epic. The group has decided to go the route of trying to get a fully functional site within the next sprint (sprint 2). This is the reason that many of the tasks are of high priority (based on 100).

A discussion of each of the tasks/User Stories took place and the difficulties will be filled in on GitHub.

Link to Burndown Charts:
https://docs.google.com/spreadsheets/d/1XJVPkzoddaY0HJMaGUNn_-xZByVyE6RBzXC0nnBDX_g/edit#gid=298116467



---------------------------------------------------------------
**SCRUM Meeting Feb 9th, 2017**

The following are notes taken from a 30 minute SCRUM meeting where each member explained where they were in the progress of their tasks and User Stories, what they were planning to do next, and if they needed any advice or assistance.

-Johnny
In charge of dashboard.
Wants top bar, but then wants dashboard controls on the side.
Discussing solution for nav bar:
Nav stack - can divide page into two
Nav flex column?
Building the Dash page.

-Ali
php and html for landing page/home page.
Blue background with box. 
Change tasks - work on another page/task

-Ho Man
Scheduling front end and back end
schedule making - 2 digits, the first is the day starting Sunday (0) and the second is the Hour(0) midnight AM
Make the table smaller by taking out checkbox. 
Can make square smaller and condense the table.
create a bit string of the days/hours and do the comparison with the string.
Routes idea:
user/username and will route you to schedule for that person.
idea: Each hour goes darker as you click it -> instead of a checkbox.

-Patrick
user table
course table
enrolment table
Set up relationship between tables.
Get it working for now with one school.
Later on try adding a second school.

-Paul
Created templates
Set up layout for meeting with an instructor
trying to get information from the db to display

-Nathan
Linked Facebook button
Trying to get it to update db. 

---------------------------------------------------------

**Meeting with TA - February 10, 2017**

Discussion on SPRINT 2 requirements.

**BurnDown Chart and Git Issues:**
Each User Story is written and the its difficulty judged with the Fibonacci scale.
However each User Story will have tasks associated with it.
Must create tasks for each User Story. Those in charge of the User Story must create their respective tasks.
Must break down current ratings from epics into User Stories based on discussions.
Use radekstepan to generate burn-down track chart based on Milestones/Issues.

**TRAVIS CI - Continuous Integration (testing):**
This initial set up should test just to make sure the site is not broken.
Unit testing can come in sprint 3. PHPUnit might be a way to do this.

**UPDATE READ-ME:**
Update read-me file with goal of the project.

**Plan SPRINT 3:**
Need to do a breakdown of User Stories and tasks for SPRINT 3. Part of the evaluation criteria.

Nothing needed to be shown for this meeting.

-------------------------------------------------------------------------
**SCRUM Minutes Feb 14, 2017**

**-Ho Man:**
Finish scheduling backend by tomorrow. Save it into the database.

**-Patrick:**
back end is complete, delete and add any number of courses.
Mock UI to test.

**-Johnny:**
Dashboard template
finding ways to display matched students.

**-Paul:**
Created UI for selecting a teacher and selecting a matching time.
Currently does not display matching time, but only email of selected teacher.
The controllers are in place for matching.
Possible editing required for controllers and models.
Created a mock user table to import for testing.


**-Nathan:**
Login Facebook done.
Travis test. Run a new build after a pull request. Test if it works or not.


**-Karine:**
add up to 7 courses
add and remove courses.
add courses as a dropdown (list of dropdown courses)
Hook up both branches (courses, karine-courses) to make it functional.

**-Ali:**
Has updated read-me document.
Will be assigned choosing a course to find a buddy and listing of matching buddies.

**-Amadou:**
Will be assigned choosing a course to find a buddy and listing of matching buddies.

**-SPRINT 3:**
Discussion about necessary user stories (what is to be completed).
Added stories to SPRINT 3. The difficulty will be assessed at the beginning of SPRINT 3 (end of the week).
Mid-SPRINT we will try to begin to add issues for SPRINT 4 to get ahead on the planning.
SPRINT 3 will rely on getting the matching algorithm set up. Most of the pages/functions use this.
Back end should be up and running.

**-Other:**
Ran through requirements for SPRINT 2.

--------------------------------------------------------------

NOTES: TA MEETING Feb 17, 2017

Demonstration:
Added social login using Facebook 
Set up availabilities calendar - with checkboxes
set up UI so you can select multiple times in one selection. (improve UI)
Find an instructor grabs TAs and Teachers to a list
Adding courses from the database to the user profile


Breakdown Review:
Demonstrating Epic/User Story for selecting available time.

**Reference the task in each _commit_.** That way it becomes traceable. Not just for every merge.
Document every single commit with an issue whether it be a separate issue or related back to a User Story.

Travis CI for continuous integration-> initial set up completed. 

Usually have two people review and comment on a pull request before merging to master.

Create labels on each task for remaining hours when creating turndown chart to make more progressive

Sprint 3 Objective:
Create login progression when creating a new user.
be able to create matches from data in tables and display that information.

----------------------------------------------------------

MEETING MINUTES Feb 21st:  If you are not working on something yet, please grab a user-Story/Task that Patrick had randomly assigned to someone on friday (just take possession of the task… or if you are not sure if that person is working on it, just ask). Sprint 3 is due MARCH 8th. It would be nice to have a working site up by the beginning of next week.
 
Currently: Karine and Patrick working on Front/Back end for selecting courses. Nathan has a script that pulls all of the Engineering/Comp Sci courses. I’m working on Front/back end for meeting an instructor. Ali working on the page that displays user's classes to select in order  to find a student to buddy with. Amadou working on the page that displays the list of matched students to choose from in order to buddy up.

---------------------------------------------------------------

NOTES: TA MEETING March 3, 2017

Went over the requirements for Sprint 3:

-Make diagram of structure: MVC 
-Unit tests to show for next week.

Explained the necessary requirements for the project model.
Demonstration of the Instructor page as it demonstrates the matched available times for both the user and the instructor.

---------------------------------------------------------------

NOTES: Meeting March 5th, 2017

-Code review for scheduling function done in `instructorMeets` branch
-Code review for meeting back-end work done in `meetings` branch

Decided that branches `instructorMeet` and `meetings` should be merged.

---------------------------------------------------------------

**TA Meeting: Friday March 10th, 2017**

All parts of the website are more or less finished. Provided an example of much of the functionality to the TA. All that remains is tying the various pages together to have a fully functional site.

Needs to be more consistency in the commits. A commit should include a clear description of what is being changed and should be appropriately linked to the issues on GitHub.

Need to ensure that user stories do not have times associated with them, only tasks should have times associated with them and that way time is not being double counted.

Showed the Project Architect chart, now located on the main Wiki page.

Continuous integration is set up.

Must focus now on validation and testing.

------------------------------------------------------------

**Meeting Minutes: Monday, March 13th, 2017**

Final version of the branch.

Initial User setup Finished? May need to fix the path to the course page in the routes.

Courses - need to fix the ID for courses to work with the current table layout.

Update free-time scheduler with multiple select boxes.

When the date passes, the meeting should close automatically. (Paul, Patrick)

Rating system - Front End, Back End (Ho Man, Karine)

Email notification - On the back-log for sprint 5 possible.

Testing done by the person who did the feature.
Create task for every unit test and Acceptance test.

Everyone - Random Site Testing for validation and bug fixes.
Unit testing - for backend features.
Acceptance Testing - For each user story - can be automated. (need more information from teacher on this testing).

------------------------------------------------------------

**Meeting Minutes: Friday, March 17th, 2017**

Agenda: Ask about requirements for Sprint 4.

* Coding style must be enforced. We can use coding standards online or create our our standard for the code. In general it must be consistent.

* Second requirement is having unit tests to test major features of the site. Unit tests are for individual chunks of code.

*The Acceptance testing has been pushed until the following sprint as per the Professor. The acceptance testing can be done manually. Find a chart online. Create acceptance test for each `User Story` (all important ones). The chart can contain both a `happy path` and an `error path`.

![](http://cdn2.softwaretestinghelp.com/wp-content/qa/uploads/2012/12/Test-case-example.jpg)
http://www.softwaretestinghelp.com/test-case-template-examples/

------------------------------------------------------------

**Meeting Minutes: Monday, March 20th, 2017**

Goal : Go over tasks and progress for Sprint 4.

Unit tests completed :

* Matching algorithm, time functions

Unit tests to be completed : 

* Scheduling

* Meetings and Meeting Requests

* Course enrollments

* User registration

Unit tests issue :

* tests are not running automatically on Travis CI

Code Standardization :

* Since code editors have different standards (indentation, brackets), perhaps an automatic code formatter can be used

* Adhere to Laravel best practices

* Comment code where possible to improve readability

BookedMeetingTraits complete, pull request created (covers student and instructor meetings)

User setup to be revamped using the Intro.js library

Discussion about acceptance testing templates, individual to each user story (for Sprint 5)

------------------------------------------------------------

**Meeting with TA: Monday, March 24th, 2017**

Demo of new functions including
* python script to get concordia's available courses
* matching algorithm for student-student and instructor-student meetings
* student-student meeting requests
* available times exclude slots where meetings have been scheduled (bug)
* overview of unit tests
* seeding the database with users, schedules, and courses

-----------------------------------------------------------------

**Short Meeting/Discussion: Thursday, March 30th, 2017**

-Discussion about Acceptance Testing.
* How to execute it.
* What should be included
* The format of the acceptance test.
* Agreement on implementation using form.
* Required fields for a test. We will include Nominal Path and Alternate path in a single test.
* Pass fail tags to be included on GitHub for the evaluation of the user story.
* Allocate 2-3 user stories per person.

-----------------------------------------------------------------

**Meeting with TA: Friday, March 31st, 2017**

* An explanation was given for what was needed for sprint 5.
* Need to do more unit tests.
* Need to have Acceptance tests for every user story. We may also include regression acceptance tests.
* It is important that people who did not contribute as much have some commits for this week to add to the project.
* We are planning to do UI updates for this week mainly.


-----------------------------------------------------------------

**Online Meeting/Discussion: Sunday, April 2nd, 2017**

Review of unit testing, should cover most application logic across 
* Controllers
* Traits

Discussion about static code analysis, options include
* Built in PHP analyzer
* PHP-Linter

Demo of setup wizard, pull request to be created.

Discussion about setup of user roles (titles).
* Compromise by adding logic in view file

Assignment of Acceptance Testing for User Stories.

Acceptance Testing Template : https://docs.google.com/spreadsheets/d/1fjRnq2Zm_P4fzFNMNYV7IJmeX-d1Ulo60TZEzTmS9tg/edit#gid=0
* #7 - Paul
* #8 - Ho Man
* #9 - Ali
* #46 - Paul
* #45 - Nathan
* #38 - Amadou
* #47 - Karine
* #48 - Karine
* #49 - Ho Man
* #50 - Ho Man
* #51 - Ho Man
* #57 - Paul
* #58 - Paul
* #59 - Johnny
* #81 - Ali
* #86 - Patrick
* #130 - Amadou
* #135 - Patrick
* #123 - Johnny
* #146 - Nathan