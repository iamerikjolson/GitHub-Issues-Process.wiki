# Array Digital Requirements process
Our Requirements process is essential is ensuring quality work to our clients. It allows us to effectively understand the needs and wants of our clients so we create a quality scope of work. At the same time it allows clients to truly understand their own requirements and needs by having to explain them to someone that has no prior insight into the project. Our process consist of two phase:

1. Roadmapping
2. Detailed Projects Requirements

## RoadMapping
We start by simply meeting with you to recognize what you

### Deliverables
1. Visual Prototypes
2. Diagram of Technical Architecture needed
3. RoadMapping Document including a lists of issues, risks, assumptions, and features

### Process
Meeting 1: Overview discussion of the background of the business/project where we nail down the required objective

Meeting 2: Review first draft of prototypes, issues, risks, assumptions, and features list needed based on the original meeting and research.

Meeting 3: Final review of the prototypes and full roadmapping document including features lists

## Beginning a RoadMapping Document:
Open the road mapping Document in the Template folder in the Company Google drive:
https://drive.google.com/drive/folders/0B1JCzWweRTu_SFFCVFRYYUoyR0U


## Project Requirement Document (PRD)
Once a project contract as begun, take the RoadMapping document and start filling out the detailed requirements.

###Individual Requirements
Requirement names in the format, "[Noun] - [Action]". Ex: "Users - Add/Edit"
The client signs off on v1 of the PRD. Save a PDF signed copy in the project folder in Google Drive with the intent that it is "frozen" and will not be modified. Number it version v1.0.
Create one GH issue per requirement.

GH Issue title should be named "req name (req #)", ex: "Users - Add/Edit (req #15)".
Add a deep link to the requirement in the Google Doc version of the PRD. Create a deep link by click on the requirement heading in the Google Doc and adding a bookmark (Insert menu >> bookmark), then copy the URL to the bookmark and paste into GH.

Create milestones two weeks apart from one another.
Milestone name v0.01, v0.02, etc. (leading up to the same version of the PRD, so when all milestones are done the last minor version will be changed in Production to match the PRD version it was built against).
Set due dates.

Assign issues to each milestone.
Use milepost to create an overall project schedule. Send to the team and client.
Versioning the PRD

### Change Log
If a change is needed then a decision needs to be made whether the change should affect the code currently being developed.

### If yes = Minor PRD versioning (e.g, v1.1)

Update the previously approved PRD (e.g. v1.0) by:

Modify the document as needed.
Annotate change in the revision log. A revision log is only needed after the PRD for a major version. Ex: In PRD v1.0, no revision log is needed. In PRD v1.1, the revision log will have one entry and clarify what was changed between v1.0 and v1.1. Include one entry for each subsequent minor revision. All increments should be in ".1"s.
Annotate the current version on the cover page
Update the file name of the Google Doc (not the PDF) to the new version number.

### If no = Major PRD version (eg v2.0)

Create a copy of the Google Doc PRD and use it as the basis for documenting the future changes.

No revision log required
Change the version number on the cover page and Google Doc file name.
Modify as needed.

**Note:** Do not modify the previous major version of the Google Doc PRD, otherwise you will modify the expectation of the work that is currently being developed.