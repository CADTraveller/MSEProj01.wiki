This page defines the common terms used between the UI and the Server. Another way to think about this is for the Controller to call the View pages in ASP.NET.
<br><br>
**Costco Dashboard**: This UI during Sprint 1/2 will show the Verticals.<br>
Data needed: Verticals Name & ID
<br><br>
**Project List**: This UI shows a list of Projects that is filtered by Verticals? (During sprint 1/2)<br>
Data needed:
- All the projects names (Function Firoozeh provided for this: Display. Field name is ProjectNames )
- For each project, the latest status received
- For each latest status received, the date 
- For each project, the manager's ID/Name
- Provide Firoozeh a way (action click) which passes the ProjectID OR Project Name which she will use to retrieve the data from AccessServer (this is Craig's part)

**Project Status**: This UI shows a project and a list of statuses as well as the christmas tree lights showing which phases has been started or not started.<br>
Data needed: All the statuses associated with a project.

**Project Details**: This UI shows a list of Details for a project which would the exact contents of the email received which caused a status update.<br>
Data needed: The exact email given a project ID