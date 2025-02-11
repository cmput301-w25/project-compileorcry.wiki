# Main User Activities and Feeds:
## MoodFollowingActivity
Responsibilities | Collaborators
-- | --
Display list of moods followed | MoodController
Recieves user input for filtering moods | UserController
Allow users to click on a mood in the list to view more of its details (location, reason, etc) | MoodActivity
Ability to refresh feed and update list with recent moods followed|  

## UserFollowingActivity
Responsibilities | Collaborators
-- | --
Display list of moods posted by followed users | MoodController
Recieves user input for searching or filtering moods or users | UserController
Allow users to click on a mood in the list to view more of its details (location, reason, etc) | MoodActivity
Ability to refresh feed and update list with recent moods posted by followed users |  

## GeolocationActivity
Responsibilities | Collaborators
-- | --
Display map of visible moods within certain distance on a map using user's current location | MoodController
Allow users to click on a mood on the map (visible by emotional state and username) to view more of its details (location, reason, etc) by launching moodActivity | MoodActivity
Ability to refresh feed and update map with new moods from any of the activities | UserController
Receives user input for filtering moods shown, i.e. show moods from personal mood history, filtered mood following list, or nearby users |  

## NavigationBar
Responsibilities | Collaborators
-- | --
Allow navigation throughout the app and be present for all activities | MoodFollowingActivity
Launch activity to show recent moods posted by followed users | UserFollowingActivity
Launch activity to show followed moods | GeolocationActivity
Launch activity to show filterable mood map | MoodEditActivity
Launch activity to show user's profile | UserActivity
Launch activity to create a new mood |  
__________________________________
# Mood
## Mood
Responsibilities | Collaborators
-- | --
Keep parent user (original poster) |  
Keep emotional state |  
Keep date |  
Keep trigger |  
Keep location |  
Keep social situation |  

## MoodActivity
Responsibilities | Collaborators
-- | --
Display a mood and its details | Mood
Allow users to send a follow request to this mood | MoodController

## MoodEditActivity
Responsibilities | Collaborators
-- | --
Display current mood details | MoodDB
Allow editing and deletion of mood details | MoodController
Validate edits made to mood | Mood
Receive user input for editing and deleting mood details |  
Receive user input to confirm changes |  


## MoodController
Responsibilities | Collaborators
-- | --
Add or delete a mood from the MoodDB and update the activities to reflect the changes | Mood
Sort moods in chronological order under the user who posted it | MoodDB
Allow user to edit a mood they have posted | MoodEditActivity
Allow user to view moods of a specific user (mood history of other users or their own) | UserActivity
Get more details of a mood selected by a user | MoodActivity
Allow user to view nearby moods | GeolocationActivity
Get moods from followed users | UserFollowingActivity
Get all followed moods | MoodFollowingActivity

## MoodDB
Responsibilities | Collaborators
-- | --
Create a new mood with a date, emotional state, and possibly a trigger/reason, location, and social situation in the Firebase Firestore database | MoodDBConnector
Update the values of a mood in the Firebase Firestore database | Mood
Get the values of a mood in the Firebase Firestore database |  
Delete the values of a mood in the Firebase Firestore database |  

## MoodDBConnector
Responsibilities | Collaborators
-- | --
Connects to the Firebase Firestore Database | MoodDB
__________________________________
# User
## User
Responsibilities | Collaborators
-- | --
Keep username |  
Keep name |  
Keep password |  
Keep profile photo |  
Keep mood history |  
Keep followed user count |  
Keep follower count |  
Keep location |  

## UserActivity
Responsibilities | Collaborators
-- | --
Display a user, their public info, and mood history | User
Start an Activity for editing user info | UserController
Show mood history of user | MoodController
Allow users to send a follow request | UserEditActivity

## UserEditActivity
<head></head><div style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; direction: ltr;"><div style="direction: ltr; margin-top: 0in; margin-left: 0in; width: 4.6562in;"><div style="direction: ltr; margin-top: 0in; margin-left: 0in; width: 4.6562in;"><div style="direction: ltr;">
Responsibilities | Collaborators
-- | --
Display current user info | UserDB
Allow editing and deletion of user info | UserController
Validate edits made to user info | User
Receive user input for editing and deleting user info |  
Receive user input to confirm changes |  


## UserController
Responsibilities | Collaborators
-- | --
Create a new or delete a user account from the UserDB | User
Stores users on a unique username as identifier | UserDB
Allow user to edit their own information | UserEditActivity
Get and show more details of a user | UserActivity

## UserDB
Responsibilities | Collaborators
-- | --
Create a new user with username, password, name, follow count, mood history, and profile photo in the Firebase Firestore database | UserDBConnector
Update the info of a user in the Firebase Firestore database | User
Get the info of a user in the Firebase Firestore database |  
Delete the info of a user in the Firebase Firestore database |  

## UserDBConnector
Responsibilities | Collaborators
-- | --
Connects to the Firebase Firestore Database | UserDB