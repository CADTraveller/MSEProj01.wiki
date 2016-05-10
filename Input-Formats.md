## This article is now obsolete, May 8, 2016 cc

 Currently (April 4 2016) status updates can be passed to the system via 2 methods, emails and REST POST calls. 

## Email Format
A legal email has 4 required fields in the subject, and an expected syntax in the body.  The required fields (ProjectID,  PhaseID, VerticalID, and ProjectName) are all placed in the subject, in that order, separated by a pipe |. So this would be a legal email subject:

02c54b4d-e85b-4bdf-8bb6-48d07f872f1c|3|4|Some Project Name

Phases and Verticals are defined as enumerations:

`
public enum Phases : int

    {
        Start_Up = 0,
        Solution_Outline = 1,
        Macro_Design = 2,
        Micro_Design = 3,
        Build_Test = 4,
        Deploy = 5,
        Transition_Close = 6
    }
    
public enum Verticals : int

    {
        Warehouse_Solutions = 0,
        Merchandising_Solutions = 1,
        Membership_Solutions = 2,
        Distribution_Solutions = 3,
        International_Solutions = 4,
        Ancillary_Solutions = 5,
        eBusiness_Soluttions = 6,
        Corporate_Solutions = 7
    }
`

The body syntax is designed to track any desired key:value pair, with colons separating keys and values. Key:Value pairs are separated with pipes.

_Key1:Value1|Task:Define new user control for activation status|Environment:N/A_

Obviously parsing this text would result in 3 key:value pairs. Internally each pair is used to populate an instance of the StatusUpdate class. Although there is some redundant data in this approach, it is simple and directly mirrors the schema of the database. The important Properties of a StatusUpdate instance are as follows:

public partial class StatusUpdate

    {
        public System.Guid ProjectID { get; set; }
        public string ProjectName { get; set; }
        public int PhaseID { get; set; }
        public Nullable<int> VerticalID { get; set; }
        public string UpdateKey { get; set; }
        public string UpdateValue { get; set; }
    }

Since the sample text above contains 3 key:value pairs, it would be parsed into a 3 item list of StatusUpdates. ProjectID, ProjectName, PhaseID and VerticalID would be identical in all 3 instances, with only the UpdateKey and UpdateValue changing between the three instances. Serialize this list to standard Json in order to create the data to send to the POST REST service.

The email address currently monitored is jayasreetestemail@gmail.com  Note that as of this writing (4/4/2016) the Azure pricing plan available for the email adapter Web Job restricts the amount of time it is allowed to run, so emails are not automatically recorded (the Web Job needs to be started manually from the Azure portal).

The URL for POST is http://costcodevops.azurewebsites.net/ProjectUpdate/Update


