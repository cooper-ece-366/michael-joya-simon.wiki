Welcome to the michael-joya-simon wiki!
# Business Outcomes
LAVA strives to assist people in finding their perfect learning community. Users are encouraged to find their “study-buddy” through LAVA to pick up a new skill, refine an existing one, and most importantly, help others learn as well.


## User Requirements
User has the ability to ...
* (UR-1) sign up/sign in to LAVA account
* (UR-2) create and edit profile
* (UR-3) search for study-buddies based on interests, skills, other demographics
* (UR-4) view and send message/study-buddy requests
* (UR-5) engage in chatrooms
* (UR-6) schedule events 
* (UR-7) post pictures and updates to their profile

## System Requirements
* (SR-1) App will be used in mobile or web browser
* (SR-2) Database stores user information

# Functional Requirements
* (FR-0) Requirement: access the LAVA app on domain name (*not known yet*) on the web <br>
* (FR-1) Requirement: From UR-1, utilize the Google sign-in API <br> 
** (FR-1-A) Assumption(s): The user has a Google account <br> 
* (FR-2) Requirement: From UR-2, the profile will display an avatar, a bio, and relevant tags/data <br> 
* (FR-3) Requirement: From UR-3, search filters include location, tags, age, gender, etc. <br> 
* (FR-4) Requirement: From UR-3, filtered results are sorted by priority <br> 
* (FR-5) Requirement: From UR-3/4, ways to proceed from search results (e.g view profile, add friend, send message) <br> 
* (FR-6) Requirement: From UR-4/5, have a messageboard, a chatroom, and pending requests <br>
* (FR-7) Requirement: From UR-5, the chatroom is live and secure <br> 
* (FR-8) Requirement: From UR-6, system queues events in scheduler <br> 
* (FR-9) Requirement: From UR-7, view feed of relevant profiles <br> 

# Non-Function Requirements 

# User Stories
* (US-1): From FR-0, purchase the domain name <br> 
* (US-2): From FR-0, configure domain name into the cloud provider of choice <br>
* (US-3): From FR-1, use the Google Sign-in API and set up front end routing capabilities for the login process <br>
* (US-4): From FR-2, create profile component to route on the webpage that can handle images and text-input <br>
* (US-5): From FR-3, implement search GUI and filter listing parameters in sidebar/search component <br> 
* (US-6): From FR-3, 

A LAVA user would start by creating their own account. This account would include information such as name, age, a brief summary about themselves, skills they are comfortable with, and skills they would love to learn (potential more data points as well but these are the major ones). Once the account is made and customized for the individual, they can find people with similar interests using the search feature, which is able to be filtered by skill, location, mutual friends, etc. If they find someone they would like to learn with, they can send a meetup request with a short description of what they intend to do with the interaction. The other user then has the option to either accept or deny this request. If accepted the two users share their contact information and can schedule a time to meetup.  

Potential SW Implementation: 

Account, encrypt password, two-factor/log-in via other platforms i.e Facebook, LinkedIn, Google for verification. Protect basic information (registration email, IPs in chat rooms).

Location services and protecting location information where relevant. Google Maps API for closest relevant people in search. 

Implementing tags and tag trees for data points - skills, interests, etc. for improved sorting. Potentially automate to local or if you are moving somewhere new, you can search for results in any area. 

Database for users and login information, with their friends list, skills, and all other data points pertaining to them. Scale as the number of users increases.

Nearby public workspace suggestion. Google Maps API - nearest wework, library, cafe, studio - depending on skill in question. Calculating the best place to meet for two people. Travel time and mode sensitive (potentially).
