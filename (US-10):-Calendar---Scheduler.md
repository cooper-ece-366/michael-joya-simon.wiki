### Engineer: Joya Debi & Michael Bentivegna
### Points: 3 & 5

#### Part 1:
From FR-8, create the frontend calendar page.  This includes a section to create a new meeting with a Friend at a given time with a specific memo.  Find a react package for a large calendar that takes up the remainder of the page and showcases any appointments the person already has scheduled.  These appointments should change color depending on their given status (ie. confirmed, outgoing, incoming).  When a new appointment is created it should send an api call to the backend that is mentioned in Part 2.

#### Part 2:
From FR-8, create a new MySQL database for meetings that have the following columns...
- ID (automatically generated)
- Requester User ID
- Addressee User ID
- Start Time
- End Time
- Memo (boolean)

The status should automatically be initialized to false and should be changed to true when a user accepts a meeting request.  A new entry should be created when a user creates a new meeting request.  An entry should be removed when the user hits the remove button when looking at a set appointment. API endpoints should be created for each of these situations.  Endpoints should also be able to produce a list of all confirmed meetings, outgoing meetings, and incoming meetings.