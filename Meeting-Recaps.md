A summary of our meeting recaps

#5April2016
In our first full meeting of the Spring quarter we outlined a schedule for our final push, and broke new work into segments which were assigned to team members. In general, we have 8 weeks left before the final presentation; 4 weeks will be aimed at new development, 3 weeks concentrating on testing, then a week for documentation. 

The assignments for the current sprint are: 
<li>Task 1: Develop new custom adapter 
- This was assigned to Jayasree in her absence
- This task is blocked until we have a sample email from Lee

<li>Task 2: Charts to UI
- Assigned to Craig
- Suggested start is Verticals (X) vs # of Updates (Y)
- Suggested tools are highcharts-ng, table-ng

<li>Task 3: Sorted table of Emails(rows) vs Keys(columns)
- Assigned to Firoozeh
- Cells would be the recorded values

<li>Task 4: Config file 
- Assigned to Hasnath
- This would define authorized users
- Requires new Web Job/App Service
- Format and location of file TBD

<li>Task 5: App Authentication
- Assigned to Laura
- To provide some security around our REST services
- At least initially, a simple list of App IDs maintained by the server
- Currently impacts Excel Add-In
- Will require new Json format (to contain App ID)
- Consider coordinating approach with Task #4

<li>Task 6: Automated REST testing
- Assigned to Jayasree
- Suggested tools to investigate, Swagger, Mocha

<br>
#2/17/2016
<li>What we did: We determined the format for our presentation to Lee on Friday
<li>What we accomplished: We have a format for the presentation and our email adapter is quasi-working
<li>What we will do:<br>
- We will meet on Friday and do a presentation for our sponsor.

#2/10/2016
<li>What we did: We reviewed our accomplishments over the past week and did a live integration session with Professor Hilerio.
<li>What we accomplished: We outlined what our next steps are for the following week and for the demo, Jayasree's email adapter now works, and Firoozeh got the login to work.
<li>What we will do:<br>
- Firoozeh will send out a request to the sponsor for a demo session<br>
- Craig will work on integrating unique Project ID's into the data access layer<br>
- Laura will implement Bootstrap's UI<br>
- Jayasree will continue testing the Email Adapter.

#2/3/2016
<li>What we did: <br>We demo'ed our working code: Craig's database & cloud interactions with the data access class to Firoozeh's controller classes to Laura's UI and showed a project being tracked from the vertical to the exact email. Jayasree's email adapter now sends emails to Firoozeh's controller, however it does not send a valid json object yet - but she is very very close. Hasnath has worked on the login however the URL does not work from the UI side.
<li> What we accomplished: <br> We learned how the AngularJS Router works as opposed to the server Router. 
<li> What we will do:<br>
Laura: Implement bootstrap with angular js directive<br>
Firoozeh will figure out if she can add a new Controller<br>
Hasnath, Firoozeh, and Laura will integrate the login UI on Sunday if needed<br>
Jayasree will work on sending a valid JSON into the database. If she needs help, she will contact Craig.<br>
Craig: Since he has been too efficient with getting his work done, he might be uploading our code to Azure.
#1/27/2016
<li>What we did: We demo'ed our working happy path from Craig's Data Access class to Firoozeh's Controller classes to Laura's Angular UI which shows a list of Projects. If you access Github, you can see it working on ProjectList.cshtml. Jayasree showed her email adapter to the group. Hasnath showed us how she has successfully created a log in on her local account and stressed that we need to focus an integration session to provide her with a working UI and Controller for her to proceed.
<li>What we accomplished: We reiterated requirements needed to be complete for our first demo to Lee
<li>What we will do:
Firoozeh will provide Laura data as per https://github.com/CADTraveller/MSEProj01/wiki/UI-to-Server-Common-Terms-&-Definitions<br>
    Laura needs to figure out how to send an action to Firoozeh's control classes to filter out more specific information and provide Hasnath a UI for her to log in. This must all be done client side.<br>
Hasnath and Firoozeh and Laura needs to work together to incorporate authentication<br>
Jayasree and Firoozeh and Craig needs to work together to incorporate an email into the system<br>

#1/20/2016
<li>What we did:
We did a short demo of our software
<li>What we accomplished:
Professor Hilerio clarified his expectations for our group. He identified goals for our first demo for Lee.
<li>What we will do:
Meet on Sunday for our first integration session and complete one happy path scenario.
#1/13/2016
<li>What we did:
We discuss our project status via Trello and how we explored our new technologies
<li>What we accomplished:
We came to the conclusion that Laura and Firoozeh were going to switch (Laura likes UI's, Firoozeh has more of an interest in the overall system)<br>
Craig looked into SQL and is having issues.<br>
<li> What we will do:<br>
Laura will look more into with UI<br>
Firoozeh will work on Controllers and ask Lee about Azure accounts as we cannot proceed without SQL<br>
Jayasree is working on getting an email into the system<br>
Hasnath is looking into logging in<br>
Craig is pushing forward with aquiring an SQL database using personal finances.<br>
#1/6/2016
<li>What we did:
We met in BANN 102 and discussed what we needed to do this quarter
<li>What we accomplished:
We defined Roles and Tasks to be performed for at least the first sprint.
<li>What we will do:<br>
Jayasree will bring Hasnath up to speed<br>
Craig will look into a free SQL option<br>
Laura will update Trello<br>
Firoozeh will email Lee requesting an in-person meeting to present our roles for this quarter<br>
On Sunday at 10am we will have an optional call-in meeting to touch base and see if any of us have any technical difficulties with Azure connections, Github, and Trello<br>
We will all begin researching our roles for this quarter and be ready to present to Lee this coming Wednesday.
<li>Related Images:<br>
One Drive\WinterQuarter\Meetings\01062016a.jpg<br>
One Drive\WinterQuarter\Meetings\01062016b.jpg 