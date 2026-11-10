# 1. Validation of Product Vision and Course Requirements

## 1.1. Product Vision Board Validation

| Element | Initial Definition | Achievement Level | Evidence |
|---|---|---|---|
| Vision | Make organizing recreational sports matches more efficient, replacing WhatsApp groups and social media with a single platform. | **High.** Matches are created, found, joined, confirmed, cancelled and discussed inside the platform. | Requirements FR1–FR24 (section 1.3); application deployed at http://local-sports.duckdns.org/ (section 1.4).
| Target group | University students, amateur athletes, groups of friends, community players and match organizers (captains). | **Medium.** The product serves organizers and players, but it has not yet been validated with users outside the team (section 3). | Usability analysis (section 3). |
| Needs | Create and join matches, coordinate schedules, confirm attendance, manage participants and fill open slots. | **High.** Creation/editing (FR1, FR2), joining and leaving (FR4–FR6), attendance (FR7), waiting list and automatic replacement (FR10, FR11), invitations (FR15, FR16), notifications (FR9.1, FR14, FR14.1), result and teams (FR20, FR24), chat (FR22), Google Calendar link (FR19). | Sections 1.3 and 7.1. |
| Product | Lightweight, responsive web app focused on football; statistics-based matchmaking planned for later. | **Medium.** The web app covers the whole match life cycle, is deployed on AWS and can be used in English and Spanish. Statistics-based recommendations (FR25) remain in the backlog, and the top menu does not collapse yet on small phone screens (section 6). | Section 6. |
| Business Goals | 1. Reduce the time required to organize recreational matches.<br>2. Reduce match cancellations.<br>3. Build an active sports community.<br>4. Improve player experience.<br>5. Encourage participation in recreational sports.<br>6. Create a scalable platform that supports multiple sports. | **Partial.** Goals 1 and 4 are mostly achieved; goals 2, 3 and 5 are partially achieved; goal 6 is not achieved yet. See the detail below. | Detail below. |


**Business goals in detail**

| Business goal | Achievement | Evidence |
|---|---|---|
| Reduce the time required to organize matches | **High.** One platform replaces the WhatsApp coordination: matches are created once, players join or wait in a list, invitations go out by name or link, and balanced teams are generated automatically. The time saved has not been measured. | FR1, FR2, FR5, FR10, FR11, FR15, FR16, FR24. |
| Reduce match cancellations | **Partial.** Attendance confirmation, the waiting list with automatic replacement and email notifications help keep matches full, but the cancellation rate was not measured. | FR7, FR10, FR11, FR9.1, FR14, FR14.1. |
| Build an active sports community | **Partial.** Favorite players (also shown in the user's profile), reports, match history, player profiles and the match chat connect players. The app is now deployed (section 1.4), but its use by people outside the team has not been measured, so community growth cannot be confirmed. | FR13, FR17, FR18, FR22. |
| Improve player experience | **Medium.** Chat, invitations, notifications, player profiles with skill level, fair teams and the English/Spanish interface improve the experience; the usability validation with users is still pending. | FR15, FR22, FR24 and section 3. |
| Encourage participation in recreational sports | **Partial.** Public matches, filters and shareable links lower the barrier to join. | FR3, FR12, FR16, FR19. |
| Create a scalable platform that supports multiple sports | **Not achieved yet.** The MVP supports football only and runs on one small EC2 instance with SQLite; the target of about 100 concurrent users was not load-tested. | Section 1.4 and section 6. |

## 1.2. Data Analytics Requirement Validation

Local Sports does not include a standalone analytics module (advanced analytics was declared out of scope for the MVP in Deliverable 1). Its data analytics capabilities are the statistics computed from match results and player ratings, which are used to inform decisions of players and organizers.

| Analytics Feature | Data Used | Insight Generated | Decision Supported |
|---|---|---|---|
| Player profile statistics (FR23) — *implemented* | Match results registered by organizers (FR20) and each player's team assignment. | Matches played, won, drawn and lost by each player. | Organizers and players can judge a player's experience before accepting a request or inviting them. |
| Average star rating and automatic skill level (FR21, FR23.1) — *implemented* | 1–5 star ratings that participants give to other participants of completed matches. | Average rating and derived level: Beginner (1.0–3.0), Intermediate (>3.0–4.0), Advanced (>4.0–5.0). | Choosing matches of the right level and balancing teams. |
| Automatic team balancing (FR24) — *implemented* | Average rating of each confirmed participant (a default of 3.0 is used until real ratings exist). | Players ordered by rating and distributed in the pattern A, B, B, A, A, B, B, A. | The organizer generates balanced teams with one confirmed action. |
| Match history (FR13) — *implemented* | Matches in which the player participated and that already took place. | A personal record of past activity. | Players review the matches they have played. |
| User reports (FR18) — *implemented* | Reports with reason and details, stored per reported player and visible in the admin panel. | Players with repeated conduct problems (for example, no-shows). | Moderation decisions by administrators. |

## 1.3. Project Requirements

Requirements are written in the format defined in Deliverable 1. The table reflects the final scope after the Sprint 4 planning, in which the requirements of the last sprint were re-focused.

**Changes with respect to Deliverable 1**
- FR19 is now *Add to Calendar* (Google Calendar link). It covers the former calendar-export requirement, which was removed from the backlog.
- Statistics-based match recommendations moved from FR19 to **FR25** (backlog).
- FR20 now registers the match result (winning team or draw) instead of updating statistics directly.
- FR22 is a simple message thread per match; real-time chat remains in the backlog as FR27.
- **FR23.1** (automatic skill level) was added.

| Requirement Identifier | Requirement Description | Developed (Yes / No) | Sprint | Responsible Team Member |
|---|---|---|---|---|
| FR1 | WHEN a registered player submits the match creation form, THE Local Sports System SHALL create a new football match. | Yes | 1 | Sebastian Cañón |
| FR2 | WHEN the match organizer creates or edits a football match, THE Local Sports System SHALL store the match details, including date, time, location, skill level, maximum number of players, and match visibility. | Yes | 1 | Sebastian Cañón |
| FR3 | WHEN a player accesses the available matches section, THE Local Sports System SHALL display all football matches with available slots. | Yes | 1 | Yohn Gaviria |
| FR4 | WHEN a player requests to join a football match that requires organizer approval, THE Local Sports System SHALL send the join request to the match organizer. | Yes | 1 | Yohn Gaviria |
| FR5 | WHEN a player requests to join a public football match with available slots, THE Local Sports System SHALL add the player to the participant list. | Yes | 1 | Ismael García |
| FR6 | IF a participant leaves a football match before it starts THEN THE Local Sports System SHALL remove the player from the participant list and update the available slots. | Yes | 1 | Ismael García |
| FR7 | WHEN a participant receives an attendance confirmation request, THE Local Sports System SHALL record the player's attendance confirmation before the match starts. | Yes | 2 | Yohn Gaviria |
| FR8 | WHEN a player opens the details of a football match, THE Local Sports System SHALL display the list of registered participants. | Yes | 2 | Yohn Gaviria |
| FR9 | WHEN the match organizer cancels a football match, THE Local Sports System SHALL cancel the match. | Yes | 2 | Sebastian Cañón |
| FR9.1 | WHEN the match organizer cancels a football match, THE Local Sports System SHALL send a push notification to all registered participants. | Yes | 2 | Sebastian Cañón |
| FR10 | WHEN a player attempts to join a football match that has reached its maximum number of participants, THE Local Sports System SHALL add the player to the waiting list. | Yes | 2 | Ismael García |
| FR11 | WHEN a participant leaves a football match with a waiting list, THE Local Sports System SHALL assign the available slot to the first player on the waiting list. | Yes | 2 | Ismael García |
| FR12 | WHEN a player searches for football matches, THE Local Sports System SHALL filter the available matches by date, location, and skill level. | Yes | 2 | Sebastian Cañón |
| FR13 | WHEN a player accesses the match history section, THE Local Sports System SHOULD display the player's completed football matches. | Yes | 3 | Yohn Gaviria |
| FR14 | WHEN a football match is updated, THE Local Sports System SHOULD send a Email notification to all affected participants. | Yes | 3 | Sebastian Cañón |
| FR14.1 | WHEN a football match is canceled, THE Local Sports System SHOULD send a Email notification to all affected participants. | Yes | 3 | Sebastian Cañón |
| FR15 | WHEN the match organizer selects players to invite, THE Local Sports System SHOULD send an invitation to the selected players. | Yes | 3 | Yohn Gaviria |
| FR16 | WHEN the match organizer requests a shareable invitation, THE Local Sports System SHOULD generate a shareable invitation link for the football match. | Yes | 3 | Sebastian Cañón |
| FR17 | WHEN a player marks another player as a favorite, THE Local Sports System SHOULD save the selected player in the favorites list. | Yes | 3 | Ismael García |
| FR18 | WHEN a player reports another player, THE Local Sports System SHOULD record the report and the selected reason. | Yes | 3 | Ismael García |
| FR19 | WHEN a participant selects the Add to Calendar option on a match they have joined, THE Local Sports System SHOULD generate a Google Calendar link prefilled with the match name, date, time, and location. | Yes | 4 | Yohn Gaviria |
| FR20 | WHEN a football match is completed, THE Local Sports System SHOULD require the match organizer to register the match result by selecting the winning team or a draw. | Yes | 4 | Ismael García |
| FR21 | WHEN a participant views a completed football match, THE Local Sports System SHOULD allow the participant to rate other participants of the match from 1 to 5 stars. | Yes | 4 | Yohn Gaviria |
| FR22 | WHEN a participant sends a message in the football match message thread, THE Local Sports System SHOULD publish the message in the thread of that match. | Yes | 4 | Ismael García |
| FR23 | WHEN a player views a player profile, THE Local Sports System SHOULD display the player's matches played, won, drawn, and lost, and the player's average star rating. | Yes | 4 | Sebastian Cañón |
| FR23.1 | WHEN a player views a player profile, THE Local Sports System SHOULD calculate and display the player's skill level (Beginner, Intermediate, or Advanced) based on the player's average star rating. | Yes | 4 | Sebastian Cañón |
| FR24 | WHEN the match organizer requests automatic team generation and confirms the action, THE Local Sports System SHOULD distribute the registered players between two teams by ordering them by average star rating and assigning them in the pattern A, B, B, A, A, B, B, A. | Yes | 4 | Sebastian Cañón |
| FR25 | WHEN a player searches for football matches, THE Local Sports System SHOULD recommend matches based on the player's statistics and playing history. | No | — | — |
| FR26 | WHEN the match organizer selects a football field while creating a match, THE Local Sports System COULD display the field's availability. | No | — | — |
| FR27 | WHEN participants open the football match chat, THE Local Sports System COULD provide a real-time chat. | No | — | — |
| FR27.1 | WHEN participants open the football match chat, THE Local Sports System COULD display live match statistics. | No | — | — |
| FR28 | THE Local Sports System WON'T provide an in-app payment system for field reservations. | No | — | — |
| FR29 | THE Local Sports System WON'T provide integration with smartwatches. | No | — | — |
| FR30 | THE Local Sports System WON'T provide AI-generated match highlights or video analysis. | No | — | — |

*Developed status as of 6 November 2026.* Requirements FR1 to FR24 (including FR19, FR21, FR23 and FR23.1) are developed; they are all the requirements of the project backlog (section 7.1), and all of them are done. FR25 to FR27.1 were not developed and are future work, and FR28 to FR30 are out of scope by definition (WON'T).

## 1.4. Deployment Validation

The application is deployed on AWS and can be opened from any browser.

- Deployment URL: http://3.233.212.186/
- Screenshot of the deployed application: 

### Match list:

<img width="1400" height="640" alt="image" src="https://github.com/user-attachments/assets/09159434-98a8-43a6-996b-2bba0e19dd81" />

### Match details:

<img width="1400" height="640" alt="image" src="https://github.com/user-attachments/assets/56336dd3-6b94-43b9-b45a-e66ab674afad" />

**How it is deployed**
- Platform: one AWS EC2 instance (Ubuntu 24.04 LTS, `t3.micro`, region us-east-1) with an Elastic IP, so the public address stays the same when the instance is stopped and started again.
- Software: Django runs with gunicorn, managed as a systemd service, behind nginx. nginx listens on port 80, serves the static files collected with `collectstatic` and forwards every other request to gunicorn.
- Production configuration: `DEBUG` is turned off, and the secret key, the allowed hosts and the Resend API key are read from a `.env` file that exists only on the server and is not in the repository.
- Database: a SQLite file on the instance.
- The step-by-step guide and the update procedure (`git pull`, `pip install`, `migrate`, `collectstatic`, restart the service) are in [`deploy/README.md`](https://github.com/scanonc/Local-Sports/blob/main/deploy/README.md).
- The automated test suite (around 270 tests in `core`, `matches` and `users`) passes on `main`.

**Deployment limitations**
- The site uses HTTP only: there is no domain name and no HTTPS certificate.
- It runs on a single small instance with SQLite, and the target of about 100 concurrent users was not load-tested.
- The server is part of an AWS Academy Learner Lab account, so the instance is available only while a lab session is running; outside it the URL does not respond.
- Email notifications work only when a valid `RESEND_API_KEY` is configured in the server's `.env` file; with a Resend test key, only the account owner's address receives emails.

---

# 2. System Design

## 2.1. Deployment View

<img width="1272" height="646" alt="Despliegue-V3" src="https://github.com/user-attachments/assets/24c959f5-31ac-4226-b26b-bbc6e8060801" />


### Description:
* Users access the app from PC/mobile via a web browser over HTTP.
* The application is deployed on AWS. The Local Sports Django project runs on an EC2 instance (Ubuntu 24.04 LTS), inside a Linux execution environment. The instance has an Elastic IP, so users reach it at http://3.233.212.186/.
* OS-level tools: Python, Git, pip, nginx. Project dependencies are installed from requirements.txt: Django, Gunicorn, resend, python-dotenv.
* Web server and application server: nginx receives the HTTP requests on port 80, serves the static files and forwards the rest to gunicorn, which runs the Django project and is started by systemd together with the instance.
* Apps: core, users, matches.
* Persistence: SQLite3 file on the instance, holding User, Match, Match_Participant, Join_Request, Notification, Favorite, Report, Invitation, Match_Message, Player_Rating, Match_Team_Assignment.
* External dependency over HTTP: Bootstrap CDN for styling.
* External dependency over HTTPS: Resend API for emails.
* Configuration: .env file holding DJANGO_DEBUG, DJANGO_SECRET_KEY, DJANGO_ALLOWED_HOSTS, DJANGO_CSRF_TRUSTED_ORIGINS and RESEND_API_KEY, loaded with python-dotenv.
* Gunicorn runs as a systemd service (local-sports.service) with three workers and loads the Django project through config.wsgi:application.
* Translation resources: locale/es/LC_MESSAGES (django.po and django.mo), loaded by Django through LOCALE_PATHS.

### Changes:
* Added the AWS node as the deployment platform. It contains the application server and excludes the client device, Bootstrap CDN and Resend API, which remain external to AWS.
* Renamed the App Server device to EC2 Instance, which now runs the Local Sports Django project.
* Updated the connections: the client device and the Bootstrap CDN now connect to AWS instead of the App Server, and the connection to Resend API now starts from AWS.
* Added nginx (web server) and gunicorn (application server) inside the EC2 instance, an Elastic IP as the public address, and the production settings read from the server's .env file.
* Updated the execution environment from Linux to Ubuntu 24.04.
* Added the Spanish translation files (django.po and django.mo) as an application resource. (No external translation service)


## 2.2. Implementation View

<img width="1272" height="646" alt="Componentes-V3" src="https://github.com/user-attachments/assets/6136a984-72e5-4b58-8340-20d5b50d5d4e" />



### Description:
* core: Manages site navigation, homepage (FR0), and general core layouts. It also displays the pending match result modal to organizers, using a context processor provided by matches (FR20). It also provides the English/Spanish language switch: a middleware chooses the language from a cookie (English by default) and the Spanish translations are kept in the locale/es catalog.
* user: Handles authentication (Signup, Login, Logout) (FR1), modules for managing favorite players (FR17, with a favorites list and a *Favorite players* section in the user's own profile) and reporting users (FR18), and the player profile with matches played, won, drawn and lost, average rating and calculated skill level (FR23, FR23.1). It exposes the notification interface consumed by matches (FR14, FR14.1).
* matches: Manages match creation (FR1, FR2), browsing/filtering (FR3, FR12), joining and waiting lists (FR5, FR10), leaving matches (FR6, FR11), attendance confirmation (FR7), participant lists (FR8), match cancellation (FR9), match history (FR13), player invitations (FR15), and shareable link generation (FR16). In Sprint 4 it also manages Add to Calendar links (FR19), match result registration (FR20), player ratings (FR21), the match message thread (FR22), automatic team generation (FR24), and the player statistics service used by the profile, team generation and join eligibility (FR23, FR23.1).
* Resend API: Handles the delivery of email notifications triggered by the matches component (FR14, FR14.1).
* Access levels: blue matches interfaces require an authenticated user (FR1 Login); red matches interfaces require an authenticated organizer (FR1 Login). The color is used only for matches interfaces, since they depend on FR1 Login from users; the interfaces of core and users are not colored because they do not depend on another component for login. FR3/FR12 BrowseMatches is uncolored because it does not require login.

### Changes:
* Added FR19 AddToCalendar, FR20 RegisterMatchResult, FR21 RatePlayers, FR22 MatchMessages and FR24 GenerateTeams interfaces to matches.
* Added FR23 PlayerProfile interface to users.
* Added FR23 PlayerStatistics interface to matches, and a new dependency from users to matches that consumes it for the player profile.
* Added FR20 PendingMatchResult interface to matches, and a new dependency from core to matches
* PlayerRating and MatchMessage use the users.User model (rater, player and author), reusing the existing matches to users dependency.
* Added the language switch (English / Spanish) to core: a locale middleware, Django's `set_language` view and the Spanish message catalog. All templates and messages of core, users and matches are marked for translation.
* Colored the matches interfaces by access level instead of drawing a dependency from each one to FR1 Login. Blue: FR1/FR2 CreateMatch, FR4 RequestJoin, FR5/FR10 JoinMatch, FR6/FR11 LeaveMatch, FR7 ConfirmAttendance, FR13 MatchHistory, FR19 AddToCalendar, FR21 RatePlayer, FR22 MatchMessages. Red (organizer only): FR9 CancelMatch, FR15 InvitePlayers, FR16 GenerateInviteLink, FR20 RegisterMatchResult, FR24 GenerateTeam.

## 2.3. Data Model

<img width="1052" height="1207" alt="DataModel-V3" src="https://github.com/user-attachments/assets/d23678d4-f114-4e8a-b178-5e9646b05681" />

### Description:
* User: id, username, email, password, profile_picture, created_at.
* Match: id, title, date_time, location, skill_level, max_players, visibility, status (active, cancelled, closed), created_at, updated_at, invite_token, invite_active, and now result, result_registered_at, FK organizer.
* MatchParticipant: id, status, attendance_confirmed, joined_at, updated_at, FK match, FK player.
* JoinRequest: id, request_date, request_status, FK player, FK match.
* Notification: id, message, is_read, created_at, FK user, FK match.
* Favorite: id, created_at, FK user, FK favorite_user_id.
* Report: id, reason, description, created_at, FK user, FK reported_user_id.
* Invitation: id, status, created_at, FK user, FK match.
* MatchMessage: id, content, created_at, FK match, FK author.
* PlayerRating: id, stars (1 to 5), updated_at, FK match, FK rater, FK player.
* MatchTeamAssignment: id, team (A or B), FK match, FK participant (unique).

### Relationships:
* User 1..N Match (as organizer)
* User 1..N MatchParticipant --- Match 1..N MatchParticipant
* User 1..N JoinRequest --- Match 1..N JoinRequest
* User 1..N Notification --- Match 1..N Notification
* User 1..N Invitation --- Match 1..N Invitation
* User 1..N Favorite
* User 1..N Report
* User 1..N MatchMessage --- Match 1..N MatchMessage
* User 1..N PlayerRating --- Match 1..N PlayerRating
* Match 1..N MatchTeamAssignment
* MatchParticipant 1...1 MatchTeamAssignment

### Changes:
* Added MatchMessage entity to support the match message thread (FR22).
* Added PlayerRating entity so participants can rate other participants from 1 to 5 stars (FR21). It has three constraints: one rating per (match, rater, player), a rater cannot rate themselves, and stars must be between 1 and 5.
* Added MatchTeamAssignment entity to store the team (A or B) assigned to each participant (FR24). Each participant has at most one assignment.
* Added result and result_registered_at fields to Match to register the match result: Team A won, Team B won, or draw (FR20).
* Added the closed value to Match.status (FR24).
* Removed User.skill_level, since the skill level is now calculated from the average star rating (FR23.1).



# 3. Usability Analysis

Local-Sports was designed to provide a simple and accessible experience for recreational football players and match organizers. The application allows users to find matches, manage participation, communicate with other players, and access their match history and statistics.

### Usability Evaluation

The usability evaluation focuses on the following user workflows:

1. Registering and logging into the application.
2. Searching for matches using the available filters.
3. Joining a match and confirming attendance.
4. Creating and managing a football match.
5. Generating balanced teams and registering match results.
6. Rating other participants after a completed match.
7. Adding a joined match to Google Calendar.

The evaluation considers the usability requirements defined in Deliverable 1, including registration time, search response time, visual feedback, form validation, navigation efficiency, and interface consistency.

### Identified Usability Issues

| Usability Issue | Severity (High / Medium / Low) | Improvement Implemented |
|---|---|---|
| Some text in the interface was difficult to read because of its typography, as identified during the Sprint 3 Review. | Medium | Typography and readability improvements were identified as necessary. Final implementation must be confirmed. |
| The navigation menu occupies considerable space on small mobile screens because it does not collapse. | Medium | Identified as a limitation for future improvement. |
| The match message thread does not update automatically when another participant sends a message. | Low | Users can view new messages by refreshing the page. Real-time messaging remains planned for future development. |

### Usability Validation Status

The team has reviewed interface issues and identified improvements during development and sprint reviews.

However, formal usability testing with external participants has not yet been documented. Therefore, no task completion rates, measured execution times, or quantitative usability results are reported.

Future usability validation should involve potential users who are not part of the development team and measure task completion, execution time, errors, and user feedback.

### Conclusion

The application provides the main workflows needed to organize and participate in recreational football matches. The usability issues identified so far are mainly related to mobile navigation, interface readability, and real-time interaction.

Further testing with potential users is necessary to validate the experience and prioritize improvements.

---

# 4. Repository

- Repository: https://github.com/scanonc/Local-Sports
- Default branch: `main`. Work branches: `feature/<name>` and `fix/<name>`. Every pull request requires one review from the Scrum Master.
- Commit messages are descriptive and use the convention `type: description (FRx)`, with `feat`, `fix`, `test`, `refactor`, `style` and `docs` as types, for example `feat: add match chat form and message post view (FR22)`.

**README - libraries and commands**

Libraries (listed in `requirements.txt`):

| Library | Purpose |
|---|---|
| Django | Web framework |
| python-dotenv | Loads configuration from the `.env` file |
| resend | Sends email notifications |
| gunicorn | Application server used in the AWS deployment |

Installation and execution (Windows commands shown first, then macOS/Linux):

```bash
git clone https://github.com/scanonc/Local-Sports.git
cd Local-Sports

python -m venv venv
.\venv\Scripts\activate          # Windows (CMD or PowerShell)
source venv/bin/activate         # macOS / Linux

pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser # optional, for the admin panel
python manage.py test            # optional, runs the automated tests
python manage.py runserver
```

Then open `http://127.0.0.1:8000/`. For email notifications, copy `.env.example` to `.env` and set `RESEND_API_KEY` and `DEFAULT_FROM_EMAIL`.

The deployment on AWS (EC2, nginx, gunicorn and systemd) and the procedure to update the server are explained in [`deploy/README.md`](https://github.com/scanonc/Local-Sports/blob/main/deploy/README.md). The language switch (EN | ES) and how to add translations are explained in [`locale/README.md`](https://github.com/scanonc/Local-Sports/blob/main/locale/README.md).

---

# 5. Executive Project Infographic

<img width="1024" height="1536" alt="Infografia" src="https://github.com/user-attachments/assets/b8e2cffc-cd7d-4a75-9b22-d8c2e7e5838e" />

* Source Code Repository: https://github.com/[scanonc/Local-Sports](https://github.com/scanonc/Local-Sports)
* Project Wiki: https://github.com/scanonc/Local-Sports/wiki
* Deployed Application: http://3.233.212.186/ (AWS)

# 6. Limitations and Future Work

**Technical limitations**
- Styles and fonts are loaded from external CDNs, so the interface depends on Internet access.
- Email delivery depends on a Resend account; with a test API key, only the account owner's address receives emails.
- The deployed version uses HTTP without a domain or HTTPS certificate, runs on one small EC2 instance with SQLite, and is reachable only while the AWS Academy lab session is running.
- On small screens the top navigation menu does not collapse into a button, so it takes a large part of a phone screen; the pages themselves do not overflow horizontally.
- The chat is not real time: messages appear when the page is opened or reloaded.

**Functional limitations**
- Football only; other sports are not supported.
- Automatic teams require an even number of confirmed participants, between 6 and 40, and can only be generated before the match starts. Teams cannot be edited manually afterwards.
- Until player ratings exist (FR21), team balancing uses the same default rating for every player.
- A match result is final: once registered it cannot be corrected, and matches without generated teams cannot receive a result.
- The interface is available in English and Spanish (button EN | ES in the menu), but notifications and emails are always written in English.

**Features that were planned but not completed**
- Statistics-based match recommendations (FR25).
- Field availability when creating a match (FR26).
- Real-time chat and live match statistics (FR27, FR27.1).
- All the requirements planned for Sprint 4 (FR19 to FR24) were completed.

**Future enhancements**
- Recommendations and matchmaking based on player statistics and ratings.
- Real-time chat and live match statistics.
- A production-grade deployment: domain name with HTTPS, a production database and monitoring.
- A mobile-friendly menu and an installable version (PWA).
- Spanish translation of notifications and emails.
- Support for more sports and integration with field booking services.

---

# 7. Project Management

## 7.1. Backlog

### https://github.com/users/scanonc/projects/4/views/1
Requirements follow the structure *As a… I want… so that…*, with acceptance criteria, tasks and responsible member.

| ID | Requirement | Acceptance Criteria | Status | Tasks | Owner |
|---|---|---|---|---|---|
| FR1 | As a registered player, I can **create a football match** so that other players can participate in it. | When a registered player submits the match creation form, the system creates a new football match. | Done | Create the match form, implement match creation logic, validate form data, save the match, and test the creation flow. | Sebastian Cañón |
| FR2 | As a match organizer, I can **store football match details** so that the match information is available to players. | When the organizer creates or edits a match, the system stores its date, time, location, skill level, maximum number of players, and visibility setting (public or approval required). | Done | Define match model fields, implement data persistence, validate match details, and support match visibility settings. | Sebastian Cañón |
| FR3 | As a player, I can **view available football matches** so that I can find games to join. | When a player accesses the match listing, the system displays the available football matches. | Done | Retrieve available matches, implement the listing view, create the match-list template, and display relevant match information. | Yohn Gaviria |
| FR4 | As a player, I can **request to join a match requiring approval** so that the organizer can decide whether I can participate. | When a player requests to join a match requiring approval, the system records the request and allows the organizer to approve or reject it. | Done | Implement the join request model, request creation, request status management, duplicate-request validation, and organizer decision handling. | Yohn Gaviria |
| FR5 | As a player, I can **join a public football match** so that I can participate without waiting for organizer approval. | When a player requests to join a public match, the system adds the player to the match if the maximum number of participants has not been reached. | Done | Implement public match joining, validate match visibility and capacity, register participants, and prevent duplicate participation. | Ismael García |
| FR6 | As a participant, I can **leave a football match** so that I can free my spot if I can no longer attend. | When a participant leaves a match, the system removes the participant and updates the available spots. | Done | Implement the leave-match action, update participant records, recalculate available spots, and validate participation permissions. | Ismael García |
| FR7 | As a registered participant, I can **confirm my attendance** so that the organizer knows whether I will attend the match. | When a participant confirms attendance, the system records the confirmation and displays the updated attendance status. | Done | Implement the attendance confirmation action, persist the attendance status, update the match details interface, and test the confirmation flow. | Yohn Gaviria |
| FR8 | As a player, I can **view match participants** so that I know who is registered for a football match. | When a player opens a match's details, the system displays the list of registered participants. | Done | Retrieve registered participants, integrate the participant list into the match detail view, update the template, and verify the displayed information. | Yohn Gaviria |
| FR9 | As a match organizer, I can **cancel a football match** so that registered participants know the game will no longer take place. | When the organizer cancels a football match, the system cancels the match and sends a push notification to all registered participants. | Done | Implement match cancellation, validate organizer permissions, update the match status, and trigger participant notifications. | Sebastian Cañón |
| FR10 | As a player, I can **join a waiting list for a full match** so that I can participate if a spot becomes available. | When a player attempts to join a match that has reached its maximum number of participants, the system adds the player to the waiting list. | Done | Implement waiting-list registration, validate match capacity, prevent duplicate entries, and store waiting-list positions. | Ismael García |
| FR11 | As a waiting-list participant, I can **receive an available spot** so that I can join a match when another participant leaves. | When a participant leaves a match with a waiting list, the system offers the available spot to the first player on the waiting list. | Done | Implement waiting-list ordering, detect available spots, offer the spot to the first waiting player, and update participation records. | Ismael García |
| FR12 | As a player, I can **filter football matches by date, location, and skill level** so that I can find games that match my preferences. | When a player searches for football matches, the system filters the available matches by date, location, and skill level. | Done | Implement filter controls, apply date, location, and skill-level filters to the match query, update the match-list template, and test filtering. | Sebastian Cañón |
| FR13 | As a player, I can **view my match history** so that I can remember the matches I have played. | When a player opens the history section, the system displays their completed football matches. | Done | Build the history view and template, query the completed matches of the player, and test the listing. | Yohn Gaviria |
| FR14 / FR14.1 | As a participant, I can **receive an email when a match is updated or cancelled** so that I do not miss important changes. | When a match is updated or cancelled, the system sends an email to all affected participants and records an in-app notification. | Done | Integrate the Resend API, write the notification services for updates and cancellations, handle sending errors, and test the notifications. | Sebastian Cañón |
| FR15 | As a match organizer, I can **invite selected players** so that the people I want can join my match. | When the organizer selects a player to invite, the system sends the invitation and the player can accept or reject it. | Done | Create the invitation model, the invite form, the accept/reject actions, and the tests. | Yohn Gaviria |
| FR16 | As a match organizer, I can **generate a shareable invitation link** so that anyone I send it to can join the match. | When the organizer requests a link, the system generates a unique shareable link for the match. | Done | Add invitation token fields, generate and regenerate the link, build the invitation page, and test the participation through the link. | Sebastian Cañón |
| FR17 | As a player, I can **mark other players as favorites** so that I can find them easily. | When a player marks another player as a favorite, the system saves that player in the favorites list. | Done | Create the FavoritePlayer model, the toggle and list views, the favorites UI, show the favorites in the user's own profile with a menu link, and the tests. | Ismael García |
| FR18 | As a player, I can **report another player** so that conduct problems are recorded. | When a player reports another player, the system records the report and the selected reason. | Done | Create the Report model, the report form and view, the match-detail link, and the tests. | Ismael García |
| FR19 | As a participant, I can **add a joined match to my Google Calendar** so that I remember when and where it takes place. | When a participant selects Add to Calendar, the system generates a Google Calendar link prefilled with the match name, date, time and location. | Done | Build the calendar link from the match data, add the button to the match detail page, and test the link. | Yohn Gaviria |
| FR20 | As a match organizer, I can **register the result of a completed match** so that the outcome is recorded. | When a match with generated teams has started and has no result, the organizer is shown a pop-up without a close button and must select the winning team or a draw. | Done | Add the result fields and migration, write the registration service, the organizer-only view and the pop-up, and the tests. | Ismael García |
| FR21 | As a participant, I can **rate other participants of a completed match** so that player skill is reflected. | When a participant views a completed match, the system allows rating other participants from 1 to 5 stars; a player cannot rate themselves, and the author can change a rating later. | Done | Create the rating model, the rating form on the completed match page, the validations, and the tests. | Yohn Gaviria |
| FR22 | As a participant, I can **send messages in the match thread** so that the group can coordinate. | When a participant sends a message, the system publishes it in the thread of that match; only the organizer and confirmed participants can post. | Done | Create the MatchMessage model, the form and post view, the thread template, the permissions, and the tests. | Ismael García |
| FR23 | As a player, I can **view a player profile with statistics** so that I know their experience. | When a player views a profile, the system displays matches played, won, drawn and lost, and the average star rating. | Done | Compute statistics from results and ratings, build the profile view and template, and test the calculations. | Sebastian Cañón |
| FR23.1 | As a player, I can **see a player's skill level** so that I know their level. | When a player views a profile, the system calculates the level from the average rating: Beginner (1.0–3.0), Intermediate (>3.0–4.0), Advanced (>4.0–5.0). | Done | Implement the level calculation, display it on the profile, and test the thresholds. | Sebastian Cañón |
| FR24 | As a match organizer, I can **generate balanced teams automatically** so that the match is fair. | When the organizer requests team generation and confirms, the system distributes the confirmed players in the pattern A, B, B, A, A, B, B, A ordered by average rating. | Done | Add the team assignment model, the distribution service, the confirmation flow, the team display, undoing the teams if a participant leaves, and the tests. | Sebastian Cañón |

## 7.2. Weekly Meetings

The weekly meetings (what each member did last week, what they will do this week and any obstacles) are recorded in the [Weeklies](https://github.com/scanonc/Local-Sports/wiki/Weeklies) page, from Weekly 2 (27/07/2026) to Weekly 17 (09/11/2026).


## 7.3. Retrospective

The following retrospective summarizes the development practices and improvement opportunities identified during Sprint 4. The final conclusions will be confirmed by the team after the Sprint Review on November 10, 2026.

### What should we continue doing? (Best Practices)

- Continue using small feature branches and pull requests for each requirement, with reviews before merging into the main branch.
- Continue writing automated tests alongside new functionalities to identify errors before integration.
- Continue keeping the GitHub Wiki, weekly meetings, and system diagrams updated throughout development.
- Continue dividing responsibilities clearly among team members to ensure progress on different requirements.
- Continue collaborating when requirements depend on functionality developed by another team member.

### What should we start doing? (Process Improvements)

- Start running the complete automated test suite after every merge into the main branch.
- Start coordinating modifications to shared files earlier to reduce integration conflicts.
- Start defining the implementation order of dependent requirements at the beginning of each sprint.
- Start agreeing on edge cases and expected system behavior before implementing related features.
- Start validating complete user workflows and collecting usability feedback from potential users.

### What should we stop doing? (Process Problems and Bottlenecks)

- Stop leaving important bug fixes until the final stages of the sprint.
- Stop postponing integration testing when multiple requirements modify the same components.
- Stop waiting for dependent requirements without establishing a clear implementation order and responsible team member.
- Stop leaving final documentation and validation evidence until the end of the sprint.

### Conclusion

Sprint 4 focused on completing the main functionalities of Local-Sports and integrating them into a functional MVP.

The team implemented features related to match results, player ratings, statistics, messaging, Google Calendar integration, and automatic team generation.

The main opportunities for improvement involve earlier integration testing, better coordination of dependent requirements, and more systematic usability validation.


# 8. Sprint Review

**Sprint:** Sprint 4

**Review Date:** November 10, 2026

**Project:** Local-Sports

**Pitch Presenter:** Yohn Gaviria

### 8.1. Project Pitch

The project pitch will be presented by Ismael García.

Local-Sports is a web application designed to simplify the organization of recreational football matches.

The platform allows players to find and join matches, while organizers can manage participants, invitations, attendance, teams, and match results.

Unlike traditional coordination through WhatsApp groups, Local-Sports centralizes the process in one platform and provides additional features such as player ratings, match history, statistics, and communication between participants.

The goal is to make recreational football more accessible, organized, and enjoyable.

**Slogan:** Less organizing, more playing.

### 8.2. Demonstration of Functionality by Member

| Member | Requirements | Demonstration |
|---|---|---|
| Sebastian Cañón | FR23, FR23.1, FR24 | Demonstrate player profiles with match statistics, average star ratings, calculated skill levels, and automatic balanced team generation. |
| Ismael García | FR17, FR20, FR22 | Demonstrate favorite players, match result registration, and the match message thread. Also present the AWS deployment and English/Spanish language switch. |
| Yohn Gaviria | FR19, FR21 | Demonstrate the Google Calendar integration for joined matches and the player rating system for completed matches. |

### 8.3. Sprint 4 Implemented Requirements

The following requirements were completed during Sprint 4:

- **FR19:** Google Calendar integration.
- **FR20:** Match result registration.
- **FR21:** Player ratings.
- **FR22:** Match message thread.
- **FR23:** Player profile statistics.
- **FR23.1:** Automatic skill level calculation.
- **FR24:** Automatic balanced team generation.

These features extend the existing match management functionality and complete the planned MVP scope.

### 8.4. Deployment

**Deployed Application:** http://3.233.212.186/

**Repository:** https://github.com/scanonc/Local-Sports

The application is deployed on an AWS EC2 instance using Django, Gunicorn, nginx, and SQLite.

Access to the deployed application depends on the availability of the AWS Academy Learner Lab session.

### 8.5. Sprint Review Feedback

The Sprint Review is scheduled for November 10, 2026.

Feedback received during the presentation and any resulting action items will be documented after the review.

### 8.6. Conclusion

Sprint 4 completes the planned MVP functionality and prepares Local-Sports for its final demonstration.

The review will present the main features implemented by each team member and demonstrate how the application supports the organization and participation of recreational football matches.

