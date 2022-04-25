### Engineer: Michael Bentivegna
### Points: 6

The frontend page for the study buddies page has already been created in a previous user story.  This should mean that once the backend endpoints are set up there should not require that much work to replace the fictitious data with real data points.  This story first requires a new table in the database called friends.  There should be 4 columns in the friends table...

-ID (automatically generated) <br>
-RequesterID (corresponds to the user ID who made the friend request)<br>
-AddresseeID (corresponds to the user receiving the request)<br>
-status (boolean -> 0 = not accepted yet , 1 = accepted)<br>

The backend should have endpoints that allow the user to see their friends, incoming requests, and outgoing request.  It should also allow the user to make a new friend request (new row in the table), accept a friend request (change status to 1), and decline a friend request (delete row from table).  There should also be a mechanism that automatically prevents repeat friend requests from being sent although this should eventually be handled by frontend logic as well. Once this is done, subtle changes to the frontend Friends page will showcase this data and allow the user to accept/decline the invite.  The Filter page will have a button on each of the user cards that, when clicked, will send the request.  Once these connections are set up without error, the story is complete.