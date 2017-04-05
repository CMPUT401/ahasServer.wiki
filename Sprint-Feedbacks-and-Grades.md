### Latest revision suggestions from meeting (April 3 11am meeting)

- patients page has a heading , client page does not , does patient page need it?
- standarize search interface , buttons should be on the right, (done for client search)
- Need to implement hamburger menu
- note that patient on the client page should look clickable(hover over should use same thing as all others)(done)
- max height set for client and patient pages so that scroll only shows when info is longer than the max height
- patient alerts should be shorter and wider
- do we want to add more information to the client search page for each client?
- alternate contact displays random comma if there is no name (done. switch order of first and last anem. no more need for coma)
- standardize the sizing on client info blocks (done. no more blocks)
- double check on all nulls on all places that there could be nulls
- does the client page at the bottom need the last modified field?
- patient page info is left aligned, client is all centered (try to make this more consistent across the app) (done. left aligned client page)
- Also contact info displays are all centered, might need to change, if we decide all will be left aligned…
- check alignment on all of the client basic info in the patient page
- need to add create contact route and protect so only admin can do this
- remove pleases from prompt headings
- rearrange side notes ui for spacing consistency
- patient page image server request is still using some incorrect values and resulting in error
- side note creation page does not clear the inputs after creating a side note, when you navigate back to the create the inputs still contain the last entered info
- an appointment should need a start date, right now the back end checks for this but the front end does not, and no feedback is given upon a failing creation.
- when creating a new user that has already had the email defined the feedback in the alert is 'undefined' , not sure if this is supposed to say that.

### SPRINT 3 MEETING FEEDBACK: Mark off your name once you have addressed it
- This bar shouldn't be visible (occasional bug) [link](http://i.imgur.com/6mX8QSZ.png) (This bar is only visible when you're still "signed in" but JWOT expired)(i believe) - done . want feedback on the current behaviour though. made it so that upon any transition to login page, if user is logged in, we auto logout. -Kristy
- No feedback/confirmation when creating client
- All patient functionality is missing (This should be done -Eric)
- You can create duplicate clients (create button is disabled after button click. re-enabled if there's a bad request -Marco)
- Data validations must be improved on all forms (stars added to mandatory fields)
- URL names must be made consistent for front end
- Searching must be made case insensitve (done in search-contacts -Kristy)
- Front end should be validating inputs better. On create client, fields shouldn't be red when they are empty
- Create button isn't disabled after first click for create client (done -Marco)
- Front end shouldn't be displaying NULLs (done for client info -Marco)
- Auto generated documentation must be implemented (front and back end)
- Server is giving 500 Errors to create patient (This is fixed on my branch, will fix push -Eric) 
### Some more points to fix
-search bar standardization (buttons always beside bar), also move buttons to the right of bar
-date displayed on new medical record is too lengthy (includes info not needed) (done, tho yet to receive feedback on current format implemented (mar 21/17) -kristy)
- Login button on main page should be aligned under text fields
- Account creation page should redirect to login page after creation
#### Patient
- Patient search doesn't search on enter
- Patient search button should be right of search bar
- Patient search bar should be resettable via passing an empty input, and a clear button should be implemented
- View patient page should show 0 or blank instead of null for all fields
- View patient page: Edit info button doesn't work
- Clicking the New Medical Record button opens a new medical record form at the bottom of the page
- View patient page: View a medical record should provide ability to view multiple records
- Create patient: gender should be a dropdown with (Male, Male Nutured, Female, Female Spayed, Unknown)
- Repoductive status should be rolled into gender
- checkid button doesn't do anything
- Create patient button provides no indication of what happend when it clicked 
#### Client
- Patient search doesn't search on enter
- Patient search button should be right of search bar
- Should show 0 or blank instead of null for all fields (done -Marco)
#### Contacts (all should be done - Kristy)
- Enter while in search bar doesn't work
- Search button should be to the right of search bar
- Clicking on a contact while search is active doesn't work
- I can create duplicate contacts (create button disabled now)
- Create contact isn't cleared out 
### Sprint 1 [95/100]

The team has done a very nice job preparing a complete documentation for their requirements. User stories also include specification of test cases. 

Please keep in mind that What we expect for project management is a clean and accurate plan for the next upcoming sprint with stories broken down into tasks and tasks assigned to people. The plan should also roughly guess what stories are to be done in future sprints (those after the next upcoming). The team should plan according to their personal capacity and schedule. The plan should be such that the minimum viable product version (The one including all major stories excluding nice to haves) is delivered after the fourth sprint.

- Requirement [40/45]
  - Project overview is missing from the team's wiki
- Software Design [15/15]
- UI Design [20/20]
- Project Management [20/20]

### Sprint 2 [85/100]

- Requirement [20/20]

  - The team has addressed all feedback from previous sprints and added a couple requirements with tests. Requirements are now finalized.

- Software Design [15/20]

  - The team has delivered 5 sequence diagrams for client list, patient interaction, calendar interaction, contact info, and login. Class diagram seems to have no problems except that it is missing the types of relationships between entities. 

- UI Design [20/25]

  - The team has not changed the storyboard. It was already finalized and complete. UI for the stories that were implemented still needs work in future.

- Code [10/15]

  - The team has promised 6 stories. Backend for all the stories are complete. 3 of the stories are missing front end. So in summary the team has completed 3 stories with integration and unit tests. Also two of the stories are acceptance tested. (Total of 86, 9 fails)

- Project Management [20/20]

  - The team has managed to follow their plan for this sprint and has delivered an enough detailed plan for their next sprint.

### Sprint3 [75/100]

Code [50/65]
- The team had promised 15 stories. 10 stories are complete. 5 stories are done but they did not make it to merge them and get them working.

Completed Stories: 
Login works, Sign up works, Create Contact, View contact, Search contact, Create client, Search client, View client, View list, View patient

Broken/Not complete Stories:
Create Patient, Create Medical records, View medical records, List medical record, Add signature to medical records

Test [15/15]
- The team has implemented API tests with 175 assertions as well as front-end tests with 160 assertions.

Doc[0/10]
- Documentation is not there

Project Management [10/10]
- The team has managed to follow their plan for this sprint and has delivered an enough detailed plan for their next sprint.


### Sprint 4 [100/100]

Code [55/55]
Doc [10/10]
Testing [25/25]
Project Management [10/10]