## Authentication Methods

### bool AddUser(string email)
This method simply records a new user in the database. It returns true if it succeeds, false if something goes wrong.

### bool IsUserAuthorized(string email)
Checcks to see if the user (email) is registered with the system, returns true if the user was found, else false.

### int GetUserRole(string email)
Returns an integer representing the assigned user role. 
* -1: User not found
* 0: top level user
* 1: slightly less privleges
* 2: Lowly, barely allowed user

### bool UpdateUserRole(string email, int newUserRole)
Used to set the privlege level of a user. If this method is not called, AddUser defaults the Role to 0. Returns true or false indicating success or failure.

### bool DeleteUser(string email)
Obvious, returns true or false indicating success.

### bool UpdateUserEmail(string oldEmail, string newEmail)
Users are stored internally with a unique identifier. Their recorded email can be changed. This currently has little utility, but is available for future development

### bool UpdateUserEmail(Guid userID, string newEmail)
Update the stored email for a user specified by the Guid ID. Returns false if the specified ID is not found, else returns true.

### Guid GetUserID(string email)
Returns the Guid ID for the specified email. If the user is not found, Guid.Empty is returned.


## Status Update & Project Methods

### bool? RecordStatusUpdate(List<StatusUpdate> updates)
Takes a list of StatusUpdate objects and records them in the database. Returns null if list is empty, true if recording succeeded, false if something goes wrong. This method is tolerant of missing ProjectID or missing ProjectName but if neither are present recording fails and false is returned. The logic is:
* If an ID  is included it is used for Project reference
    * If the ID is not already recorded a new Project record is created. If no ProjectName is included placeholder text is populated to that field
    * If the ID is already recorded the ProjectName will be updated if the incoming one is different from what’s on record
* If there is a ProjectName in the update, but no ProjectID
    * The database is searched for the ProjectName, and the ID is retrieved from the first matching Project.
    * If the ProjectName is not in the database, a new Project is created and a Guid ID is assigned to it.

### bool UpdateProjectUpdatePhase(StatusUpdate update, int newPhaseId)
Working from the supplied reference update this methods finds all StatusUpdates that came in from the related ProjectUpdate and write the new PhaseID to them. If the arguments aren't legal false is returned

### bool UpdateProjectVertical(int newVerticalID, Guid? projectID = null, string projectName = "")
Used to assign an existing Project to a new Vertical. "projectID" and "projectName" are both optional but if neither are supplied the method fails and returns false. If no Project with this ID and/or Name is found false is returned, else the VerticalID entry for the Project is updated in the Projects table and true is returned.

### List<StatusUpdate> GetAllUpdatesFOrProjectPhase(string projectID, int phaseID)
Returns a list of all recorded updates for a particular project and phase. Note that the enum Phases can be used to indicate the PhaseID.

### List<Project> GetAllProjectNames()
Returns a list of all recorded Projects as StatusUpdatesModel.Project objects.

### List<StatusUpdate> GetAllUpdatesForProject(string projectID)
Returns all existing StatusUpdates for a particular project.

### List<Project> GetAllProjectsForVertical(int verticalID)
Returns a list of all of the Projects that exist for a particular Vertical. Note that the enum Verticals can be used to indicate the VerticalID.

### List<Project> GetProjectIDs(string ProjectName, int VerticalID)
Returns a list of Project objects which contain ProjectID Guids (among other properties). Both parameters are optional:
* No ProjectName & No VerticalID will return all Guids on record
* ProjectName with no VerticalID will return all Projects with that name
* ProjectName & VerticalID will return all Projects with that name, in that Vertical
* No ProjectName with VerticalID >= 0 will return all projects in that Vertical

### List<StatusUpdate> GetUpdatesForKey(string updateKey, Guid? projectID = null, int phaseID = -1, bool getOnlyLatest = false)
Returns a list of status updates which contain a particular key. The other arguments projectID and phaseID are optional. If a projectID is specified, only StatusUpdates from that project are returned. Ditto for the phaseID, if one is specified then only updates for that phase are returned.

getOnlyLates should be self-explanatory
   