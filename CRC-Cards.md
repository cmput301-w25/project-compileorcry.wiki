# Main User Activities and Feeds:
## MoodFollowingActivity
Responsibilities | Collaborators
-- | --
Display list of moods followed | MoodController
Recieves user input for filtering moods | UserController
Allow users to click on a mood in the list to view more of its details (location, reason, etc) | MoodActivity
Ability to refresh feed and update list with recent moods posted by followed users |  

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
Allow users to click on a mood on the map (visible by emotional state and username) to view more of its details (location, reason, etc) | MoodActivity
Ability to refresh feed and update map with new moods from any of the activities | UserController
Recieves user input for filtering moods shown, i.e. show moods from personal mood history, filtered mood following list, and nearby users |  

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
## MoodEditActivity

## MoodController
## MoodDB
## MoodDBConnector
__________________________________
# User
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

## User
## UserActivity
## UserEditActivity

## UserController
## UserDB
## UserDBConnector