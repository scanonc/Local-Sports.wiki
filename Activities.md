# **Vision Board**

<img width="776" height="545" alt="VisionBoard" src="https://github.com/user-attachments/assets/22a47a4a-0214-4605-84fd-0abefaa8bf38" />

***


# **Requirements Prioritisation**

ID | Functionality | Priority
-- | -- | --
FR1 | Create a sports match. | Must
FR2 | Define match details. | Must
FR3 | Browse available matches. | Must
FR4 | Accept or reject join requests. | Must
FR5 | Join a match. | Must
FR6 | Leave a match. | Must
FR7 | Confirm attendance before a match. | Must
FR8 | View the list of participants. | Must
FR9 | Cancel a match. | Must
FR10 | Waiting list for full matches. | Must
FR11 | Automatic replacement suggestions. | Must
FR12 | Filter matches by date, location, and skill level. | Must
FR13 | Match history. | Should
FR14 | Notifications for match updates. | Should
FR15 | Invite players to a match. | Should
FR16 | Share match invitation link. | Should
FR17 | Favorite players. | Should
FR18 | Report users. | Should
FR19 | Statistics-based matchmaking recommendations. | Should
FR20 | Player performance statistics. | Should
FR21 | Player rating system. | Should
FR22 | Match comments. | Should
FR23 | Player profiles with statistics. | Should
FR24 | Team balancing based on ratings. | Should
FR25 | Calendar integration. | Could
FR26 | Integration with field availability. | Could
FR27 | Real-time chat and statistics. | Could
FR28 | In-app payment system for field reservations. | Won't
FR29 | Integration with smartwatches. | Won't
FR30 | AI-generated match highlights and video analysis. | Won't

***

# Requirements Specification

## Must Have

| ID | Priority | Requirement |
|----|----------|-------------|
| RF-01 | Must | **IF** a registered player submits the match creation form **THEN THE Local Sports System SHALL** create a new football match. |
| RF-02 | Must | **IF** the match organizer creates or edits a football match **THEN THE Local Sports System SHALL** store the match details, including date, time, location, skill level, maximum number of players, and match visibility (public or approval required). |
| RF-03 | Must | **IF** a player accesses the matches page **THEN THE Local Sports System SHALL** display all available football matches. |
| RF-04 | Must | **IF** a player requests to join a football match that requires approval **THEN THE Local Sports System SHALL** send the join request to the match organizer for approval or rejection. |
| RF-05 | Must | **IF** a player requests to join a public football match with available slots **THEN THE Local Sports System SHALL** add the player to the participant list. |
| RF-06 | Must | **IF** a participant decides to leave a football match before it starts **THEN THE Local Sports System SHALL** remove the player from the participant list and update the available slots. |
| RF-07 | Must | **IF** a participant receives an attendance confirmation request **THEN THE Local Sports System SHALL** record the player's attendance confirmation before the match starts. |
| RF-08 | Must | **IF** a player opens the details of a football match **THEN THE Local Sports System SHALL** display the list of registered participants. |
| RF-09 | Must | **IF** the match organizer cancels a football match **THEN THE Local Sports System SHALL** cancel the match and notify all registered participants through a push notification. |
| RF-10 | Must | **IF** a player attempts to join a football match that has reached its maximum capacity **THEN THE Local Sports System SHALL** add the player to the waiting list. |
| RF-11 | Must | **IF** a participant leaves a football match that has a waiting list **THEN THE Local Sports System SHALL** suggest the available slot to the first eligible player in the waiting list. |
| RF-12 | Must | **IF** a player searches for football matches **THEN THE Local Sports System SHALL** filter the available matches by date, location, and skill level. |

## Should Have

| ID | Priority | Requirement |
|----|----------|-------------|
| RF-13 | Should | **IF** a player accesses the match history section **THEN THE Local Sports System SHALL** display the player's completed football matches. |
| RF-14 | Should | **IF** a football match is updated or canceled **THEN THE Local Sports System SHALL** send a push notification to all affected participants. |
| RF-15 | Should | **IF** the match organizer selects players to invite **THEN THE Local Sports System SHALL** send match invitations to the selected players. |
| RF-16 | Should | **IF** the match organizer requests an invitation link **THEN THE Local Sports System SHALL** generate a shareable invitation link for the football match. |
| RF-17 | Should | **IF** a player marks another player as a favorite **THEN THE Local Sports System SHALL** save the selected player in the favorites list. |
| RF-18 | Should | **IF** a player submits a report against another player **THEN THE Local Sports System SHALL** record the report and its corresponding reason. |
| RF-19 | Should | **IF** a player searches for football matches **THEN THE Local Sports System SHALL** recommend suitable matches based on the player's statistics and playing history. |
| RF-20 | Should | **IF** a football match is completed **THEN THE Local Sports System SHALL** update each participant's performance statistics. |
| RF-21 | Should | **IF** a football match is completed **THEN THE Local Sports System SHALL** allow participants to rate other players. |
| RF-22 | Should | **IF** a participant submits a comment after a football match **THEN THE Local Sports System SHALL** publish the comment on the match page. |
| RF-23 | Should | **IF** a player views another player's profile **THEN THE Local Sports System SHALL** display the player's statistics and ratings. |
| RF-24 | Should | **IF** the match organizer requests automatic team generation **THEN THE Local Sports System SHALL** balance the teams according to the players' ratings. |

## Could Have

| ID | Priority | Requirement |
|----|----------|-------------|
| RF-25 | Could | **IF** a participant selects the "Add to Calendar" option **THEN THE Local Sports System SHALL** export the football match information to the player's calendar. |
| RF-26 | Could | **IF** the match organizer selects a football field while creating a match **THEN THE Local Sports System SHALL** display the field's availability. |
| RF-27 | Could | **IF** participants open the football match chat **THEN THE Local Sports System SHALL** provide a real-time chat and display live match statistics. |

***