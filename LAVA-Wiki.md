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
* (UR-6) schedule events in calendar
* (UR-7) post pictures and updates to their profile

## System Requirements
* (SR-1) App will be used in mobile or web browser
* (SR-2) Database stores user information

# Functional Requirements





A LAVA user would start by creating their own account. This account would include information such as name, age, a brief summary about themselves, skills they are comfortable with, and skills they would love to learn (potential more data points as well but these are the major ones). Once the account is made and customized for the individual, they can find people with similar interests using the search feature, which is able to be filtered by skill, location, mutual friends, etc. If they find someone they would like to learn with, they can send a meetup request with a short description of what they intend to do with the interaction. The other user then has the option to either accept or deny this request. If accepted the two users share their contact information and can schedule a time to meetup.  

Potential SW Implementation: 

Account, encrypt password, two-factor/log-in via other platforms i.e Facebook, LinkedIn, Google for verification. Protect basic information (registration email, IPs in chat rooms).

Location services and protecting location information where relevant. Google Maps API for closest relevant people in search. 

Implementing tags and tag trees for data points - skills, interests, etc. for improved sorting. Potentially automate to local or if you are moving somewhere new, you can search for results in any area. 

Database for users and login information, with their friends list, skills, and all other data points pertaining to them. Scale as the number of users increases.

Nearby public workspace suggestion. Google Maps API - nearest wework, library, cafe, studio - depending on skill in question. Calculating the best place to meet for two people. Travel time and mode sensitive (potentially).
