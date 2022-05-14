# Welcome to the Lava Wiki!

## UML Diagram

![UML Diagram](https://user-images.githubusercontent.com/66694978/168400210-26f92091-3514-48db-a8ef-955655bd1730.PNG)

## Class Hierarchy Diagram

![Class Hierarchy](https://user-images.githubusercontent.com/66694978/168404495-a3d8780c-a08c-47de-8435-faca1b735dd3.PNG)

## Sequence Diagram

![Sequence Diagram](https://user-images.githubusercontent.com/66694978/168402213-dbc1ae23-531f-42b2-a69e-7ed245b7d4c5.PNG)

## Business Outcomes
Lava strives to assist people in finding their perfect learning community. Users are encouraged to find their “Study-Buddy” through Lava to pick up a new skill, refine an existing one, and most importantly, help others learn as well.

## Sprint Planning
Sprints and Sprint Reviews can be found [here](https://github.com/cooper-ece-366/michael-joya-simon/wiki/Sprint-Plans-&-Reviews) <br> <br>

Links to Detailed User Stories... <br>
[US-3: Setup Authentication Login](https://github.com/cooper-ece-366/michael-joya-simon/wiki/(US-3):-Setup-Authentication-Login) <br>
[US-4: Create Edit Profile](https://github.com/cooper-ece-366/michael-joya-simon/wiki/(US-4):-Create-Edit-Profile) <br>
[US-5: Filtering Tool](https://github.com/cooper-ece-366/michael-joya-simon/wiki/(US-5):-Filtering-Tool) <br>
[US-6: Initial React App Setup](https://github.com/cooper-ece-366/michael-joya-simon/wiki/(US-6):-Initial-React-App-Setup) <br>
[US-7: Wireframe Frontend](https://github.com/cooper-ece-366/michael-joya-simon/wiki/(US-7):-Wireframe-Frontend) <br>
[US-8: See Study Buddies](https://github.com/cooper-ece-366/michael-joya-simon/wiki/(US-8):-See-Study-Buddies) <br>
[US-9: View User from Filter](https://github.com/cooper-ece-366/michael-joya-simon/wiki/(US-9):-View-User-From-Filter) <br>
[US-10: Calendar Scheduler](https://github.com/cooper-ece-366/michael-joya-simon/wiki/(US-10):-Calendar---Scheduler) <br>
[US-11: Connect Edit Profile to Database](https://github.com/cooper-ece-366/michael-joya-simon/wiki/(US-11):-Connect-Edit-Profile-to-Database) <br>
[US-12: Study Buddies Backend Connection](https://github.com/cooper-ece-366/michael-joya-simon/wiki/(US-12):-Study-Buddies-Connection) <br>
[US-13: Get Filter Tool to Properly filter Lava Users](https://github.com/cooper-ece-366/michael-joya-simon/wiki/(US-13):-Get-Filter-Tool-to-Properly-Query-Other-Lava-Users) <br>
[US-14: Make Snap Profile Component](https://github.com/cooper-ece-366/michael-joya-simon/wiki/(US-14):-Make-Snap-Profile-Component) <br>
[US-15: Unit Testing](https://github.com/cooper-ece-366/michael-joya-simon/wiki/(US-15):-Unit-Testing) <br>
[US-16: Overall Website CSS](https://github.com/cooper-ece-366/michael-joya-simon/wiki/(US-16):-Overall-Website-CSS) <br>

## Requirements Engineering & Corresponding User Stories

### User Requirements
User has the ability to...
* (UR-1) sign up/sign in to LAVA account
* (UR-2) create and edit profile
* (UR-3) search for study-buddies based on interests, skills, other demographics
* (UR-4) view and send message/study-buddy requests
* (UR-5) engage in chatrooms
* (UR-6) schedule events 
* (UR-7) post pictures and updates to their profile

### System Requirements
* (SR-1) App will be used in mobile or web browser
* (SR-2) Database stores user information

### Functional Requirements
* (FR-0) Requirement: access the LAVA app on domain name (*not known yet*) on the web <br>
* (FR-1) Requirement: From UR-1, utilize the Google sign-in API <br> 
   * (FR-1-A) Assumption(s): The user has a Google account <br> 
* (FR-2) Requirement: From UR-2, the profile will display an avatar, a bio, and relevant tags/data <br> 
* (FR-3) Requirement: From UR-3, search filters include location, tags, age, gender, etc. <br> 
* (FR-4) Requirement: From UR-3, filtered results are sorted by priority <br> 
* (FR-5) Requirement: From UR-3/4, ways to proceed from search results (e.g view profile, add friend, send message) <br> 
* (FR-6) Requirement: From UR-4/5, have a messageboard, a chatroom, and pending requests <br>
* (FR-7) Requirement: From UR-5, the data is live and secure <br> 
* (FR-8) Requirement: From UR-6, system queues events in scheduler <br> 
* (FR-9) Requirement: From UR-7, view feed of relevant profiles <br> 
* (FR-10) Requirement: From UR-3/4, easily navigate home page, with profile, feed, friends <br>
* (FR-11) Requirement: From UR-1, pages and the transitions between them should look professional <br>

### Summarized User Stories
* (US-1): From FR-0, purchase the domain name <br> 
* (US-2): From FR-0, configure domain name into the cloud provider of choice <br>
* (US-3): From FR-1, use the Google/Facebook/Github Authenticator API and set up front end routing capabilities for the login process <br>
* (US-4): From FR-2, create profile component to route on the webpage that can handle images and text-input <br>
* (US-5): From FR-3, implement search GUI and filter listing parameters in sidebar/search component <br> 
* (US-6): From FR-3, create react app and set up initial routing <br> 
* (US-7): From FR-10, wireframe lava application <br> 
* (US-8): From FR-10, create Study Buddy page that shows list of friends and friend requests <br> 
* (US-9): From FR-5, view user when clicked on in the filtering component displaying all relevant information <br> 
* (US-10): From FR-8, make calendar component that showcases all new events and plans that have been created <br>
* (US-11): From FR-5, make frontend "Edit Profile" tab properly save data and connect to backend with API get/post requests <br>
* (US-12): From FR-5, create table in MySQL database for friends and incoming/outgoing requests and connect to "Study Buddies" page on the frontend <br>
* (US-13): From FR-5, make filtering tool connect to backend users table and properly query using parameters in filter <br>
* (US-14): From FR-10, make profile/bio component visible on homepage and friends page with routing to profile and edit feature. <br>
* (US-15): From FR-3/4, complete unit testing for backend java functions <br>
* (US-16): From FR-11, finalize website css and formatting for final presentation and demo <br>



