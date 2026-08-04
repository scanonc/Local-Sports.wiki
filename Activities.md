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
| FR1 | Must | **IF** a registered player submits the match creation form **THEN THE Local Sports System SHALL** create a new football match. |
| FR2 | Must | **IF** the match organizer creates or edits a football match **THEN THE Local Sports System SHALL** store the match details, including date, time, location, skill level, maximum number of players, and match visibility (public or approval required). |
| FR3 | Must | **IF** a player accesses the available matches section **THEN THE Local Sports System SHALL** display all available football matches. |
| FR4 | Must | **IF** a player requests to join a football match that requires organizer approval **THEN THE Local Sports System SHALL** send the join request to the match organizer for approval or rejection. |
| FR5 | Must | **IF** a player requests to join a public football match with available slots **THEN THE Local Sports System SHALL** add the player to the participant list. |
| FR6 | Must | **IF** a participant leaves a football match before it starts **THEN THE Local Sports System SHALL** remove the player from the participant list and update the available slots. |
| FR7 | Must | **IF** a participant receives an attendance confirmation request **THEN THE Local Sports System SHALL** record the player's attendance confirmation before the match starts. |
| FR8 | Must | **IF** a player opens the details of a football match **THEN THE Local Sports System SHALL** display the list of registered participants. |
| FR9 | Must | **IF** the match organizer cancels a football match **THEN THE Local Sports System SHALL** cancel the match and send a push notification to all registered participants. |
| FR10 | Must | **IF** a player attempts to join a football match that has reached its maximum number of participants **THEN THE Local Sports System SHALL** add the player to the waiting list. |
| FR11 | Must | **IF** a participant leaves a football match with a waiting list **THEN THE Local Sports System SHALL** offer the available slot to the first player on the waiting list. |
| FR12 | Must | **IF** a player searches for football matches **THEN THE Local Sports System SHALL** filter the available matches by date, location, and skill level. |

## Should Have

| ID | Priority | Requirement |
|----|----------|-------------|
| FR13 | Should | **IF** a player accesses the match history section **THEN THE Local Sports System SHALL** display the player's completed football matches. |
| FR14 | Should | **IF** a football match is updated or canceled **THEN THE Local Sports System SHALL** send a push notification to all affected participants. |
| FR15 | Should | **IF** the match organizer selects players to invite **THEN THE Local Sports System SHALL** send an invitation to the selected players. |
| FR16 | Should | **IF** the match organizer requests a shareable invitation **THEN THE Local Sports System SHALL** generate a shareable invitation link for the football match. |
| FR17 | Should | **IF** a player marks another player as a favorite **THEN THE Local Sports System SHALL** save the selected player in the favorites list. |
| FR18 | Should | **IF** a player reports another player **THEN THE Local Sports System SHALL** record the report and the selected reason. |
| FR19 | Should | **IF** a player searches for football matches **THEN THE Local Sports System SHALL** recommend matches based on the player's statistics and playing history. |
| FR20 | Should | **IF** a football match is completed **THEN THE Local Sports System SHALL** update each participant's performance statistics. |
| FR21 | Should | **IF** a football match is completed **THEN THE Local Sports System SHALL** allow participants to rate other players. |
| FR22 | Should | **IF** a participant submits a comment after a football match **THEN THE Local Sports System SHALL** publish the comment on the match page. |
| FR23 | Should | **IF** a player views another player's profile **THEN THE Local Sports System SHALL** display the player's statistics and ratings. |
| FR24 | Should | **IF** the match organizer requests automatic team generation **THEN THE Local Sports System SHALL** balance the teams according to the players' ratings. |

## Could Have

| ID | Priority | Requirement |
|----|----------|-------------|
| FR25 | Could | **IF** a participant selects the **Add to Calendar** option **THEN THE Local Sports System SHALL** export the football match information to the player's calendar. |
| FR26 | Could | **IF** the match organizer selects a football field while creating a match **THEN THE Local Sports System SHALL** display the field's availability. |
| FR27 | Could | **IF** participants open the football match chat **THEN THE Local Sports System SHALL** provide a real-time chat and display live match statistics. |

## Won't Have (MVP)

The following requirements are **out of scope** for the current MVP and will not be implemented during this iteration.

| ID | Priority | Functionality |
|----|----------|---------------|
| FR28 | Won't | In-app payment system for field reservations. |
| FR29 | Won't | Integration with smartwatches. |
| FR30 | Won't | AI-generated match highlights and video analysis. |

## Elevator Pitch

Good morning.

Our project, Local Sports, developed by Sebastián Cañón, Ismael García, and Yohn Gaviria, was inspired by a very common problem among people who play recreational sports, especially football. Today, most matches are organized through WhatsApp groups or social media, which often leads to confusion when finding players, confirming attendance, replacing players who cancel at the last minute, and keeping track of participants. As a result, many matches start with missing players or require a lot of time and effort to organize.

To solve this problem, we developed Local Sports, a web application that centralizes the entire match organization process. The platform allows users to register, create matches by specifying the date, time, location, skill level, and maximum number of players. In addition, other players can browse available matches, request to join, or join instantly if the match is public. Organizers can accept or reject requests, manage waiting lists, and participants receive notifications whenever there are important updates, such as a cancellation or changes to a match. In future versions, we also plan to implement a recommendation system based on player statistics and skill level to help users find matches that best suit their abilities.

At the moment, the project is in the planning and requirements definition stage. We have already completed the functional and non-functional requirements specification, organized the Product Backlog, planned the project into sprints, and designed the database structure. With this foundation, we are ready to begin developing the MVP using Python, Django, and Bootstrap, following the Scrum agile methodology.

With Local Sports, our goal is to make organizing football matches faster, easier, and much more efficient, allowing players to spend more time enjoying the game and less time coordinating through messages.

Thank you.
***