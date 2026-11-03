# Deliverable 4: PMV + Documentation

**Project:** Local Sports · **Team:** Sebastián Cañón, Ismael García, Yohn Gaviria · **Repository:** https://github.com/scanonc/Local-Sports

> Status of this document: **2 November 2026**. Items marked **[TODO]** must be completed by the team before delivery.

---

# 1. Validation of Product Vision and Course Requirements

## 1.1. Product Vision Board Validation

| Element | Initial Definition | Achievement Level | Evidence |
|---|---|---|---|
| Vision | Make organizing recreational sports matches more efficient, replacing WhatsApp groups and social media with a single platform. | **High.** Matches are created, found, joined, confirmed, cancelled and discussed inside the platform. | Requirements FR1–FR18, FR20, FR22 and FR24 (section 1.3). Screenshots: **[TODO: add 2–3 screenshots: match list, match detail, teams]** |
| Target group | University students, amateur athletes, groups of friends, community players and match organizers (captains). | **Medium.** The product serves organizers and players, but it has not yet been validated with users outside the team (section 3). | Usability analysis (section 3). **[TODO: update once usability sessions are done]** |
| Needs | Create and join matches, coordinate schedules, confirm attendance, manage participants and fill open slots. | **High.** Creation/editing (FR1, FR2), joining and leaving (FR4–FR6), attendance (FR7), waiting list and automatic replacement (FR10, FR11), invitations (FR15, FR16), notifications (FR9.1, FR14, FR14.1), result and teams (FR20, FR24), chat (FR22). | Sections 1.3 and 7.1. |
| Product | Lightweight, responsive web app focused on football; statistics-based matchmaking planned for later. | **Medium.** The web app covers the whole match life cycle. Statistics-based recommendations (FR25) remain in the backlog. | Section 6. |
| Business Goals | 1. Reduce the time required to organize recreational matches.<br>2. Reduce match cancellations.<br>3. Build an active sports community.<br>4. Improve player experience.<br>5. Encourage participation in recreational sports.<br>6. Create a scalable platform that supports multiple sports. | **Partial.** Goals 1 and 4 are mostly achieved; goals 2, 3 and 5 are partially achieved; goal 6 is not achieved yet. See the detail below. | Detail below. |


**Business goals in detail**

| Business goal | Achievement | Evidence |
|---|---|---|
| Reduce the time required to organize matches | **High.** One platform replaces the WhatsApp coordination: matches are created once, players join or wait in a list, invitations go out by name or link, and balanced teams are generated automatically. The time saved has not been measured. | FR1, FR2, FR5, FR10, FR11, FR15, FR16, FR24. |
| Reduce match cancellations | **Partial.** Attendance confirmation, the waiting list with automatic replacement and email notifications help keep matches full, but the cancellation rate was not measured. | FR7, FR10, FR11, FR9.1, FR14, FR14.1. |
| Build an active sports community | **Partial.** Favorite players, reports, match history and the match chat connect players, but there is no real community yet because the app is not publicly deployed. | FR13, FR17, FR18, FR22. |
| Improve player experience | **Medium.** Chat, invitations, notifications and fair teams improve the experience; the usability validation with users is still pending. | FR15, FR22, FR24 and section 3. |
| Encourage participation in recreational sports | **Partial.** Public matches, filters and shareable links lower the barrier to join. | FR3, FR12, FR16, FR19. |
| Create a scalable platform that supports multiple sports | **Not achieved yet.** The MVP supports football only and runs on SQLite; the target of about 100 concurrent users was not load-tested. | Section 1.4 and section 6. |

## 1.2. Data Analytics Requirement Validation

Local Sports does not include a standalone analytics module (advanced analytics was declared out of scope for the MVP in Deliverable 1). Its data analytics capabilities are the statistics computed from match results and player ratings, which are used to inform decisions of players and organizers.

| Analytics Feature | Data Used | Insight Generated | Decision Supported |
|---|---|---|---|
| Player profile statistics (FR23) (Sprint 4; **[TODO: update status]**) | Match results registered by organizers (FR20) and each player's team assignment. | Matches played, won, drawn and lost by each player. | Organizers and players can judge a player's experience before accepting a request or inviting them. |
| Average star rating and automatic skill level (FR21, FR23.1) (Sprint 4; **[TODO: update status]**) | 1–5 star ratings that participants give to other participants of completed matches. | Average rating and derived level: Beginner (1.0–3.0), Intermediate (>3.0–4.0), Advanced (>4.0–5.0). | Choosing matches of the right level and balancing teams. |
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
| FR19 | WHEN a participant selects the Add to Calendar option on a match they have joined, THE Local Sports System SHOULD generate a Google Calendar link prefilled with the match name, date, time, and location. | No (in progress) | — | Yohn Gaviria |
| FR20 | WHEN a football match is completed, THE Local Sports System SHOULD require the match organizer to register the match result by selecting the winning team or a draw. | Yes | 4 | Ismael García |
| FR21 | WHEN a participant views a completed football match, THE Local Sports System SHOULD allow the participant to rate other participants of the match from 1 to 5 stars. | No (in progress) | — | Yohn Gaviria |
| FR22 | WHEN a participant sends a message in the football match message thread, THE Local Sports System SHOULD publish the message in the thread of that match. | Yes | 4 | Ismael García |
| FR23 | WHEN a player views a player profile, THE Local Sports System SHOULD display the player's matches played, won, drawn, and lost, and the player's average star rating. | No (planned) | — | **[TODO]** |
| FR23.1 | WHEN a player views a player profile, THE Local Sports System SHOULD calculate and display the player's skill level (Beginner, Intermediate, or Advanced) based on the player's average star rating. | No (planned) | — | **[TODO]** |
| FR24 | WHEN the match organizer requests automatic team generation and confirms the action, THE Local Sports System SHOULD distribute the registered players between two teams by ordering them by average star rating and assigning them in the pattern A, B, B, A, A, B, B, A. | Yes | 4 | Sebastian Cañón |
| FR25 | WHEN a player searches for football matches, THE Local Sports System SHOULD recommend matches based on the player's statistics and playing history. | No | — | — |
| FR26 | WHEN the match organizer selects a football field while creating a match, THE Local Sports System COULD display the field's availability. | No | — | — |
| FR27 | WHEN participants open the football match chat, THE Local Sports System COULD provide a real-time chat. | No | — | — |
| FR27.1 | WHEN participants open the football match chat, THE Local Sports System COULD display live match statistics. | No | — | — |
| FR28 | THE Local Sports System WON'T provide an in-app payment system for field reservations. | No | — | — |
| FR29 | THE Local Sports System WON'T provide integration with smartwatches. | No | — | — |
| FR30 | THE Local Sports System WON'T provide AI-generated match highlights or video analysis. | No | — | — |

*Developed status as of 2 November 2026.* FR19 and FR21 are in progress, and FR23 and FR23.1 are planned for Sprint 4. **[TODO: update before delivery.]**

## 1.4. Deployment Validation

**[TODO: choose one option and delete the other.]**

**Option A — the application is deployed**
- Deployment URL: **[TODO]**
- Screenshot of the deployed application: **[TODO]**
- Deployment limitations: **[TODO]**

**Option B — the application is not publicly available**

The application is not publicly deployed. The project was built for development and demonstration inside the course, with Django's development server and a local SQLite database, so it has no production hosting, domain or production configuration (`DEBUG` enabled, no production database).

Alternative evidence that the application runs correctly:
- It runs from a clean clone following the steps in the repository README (section 4).
- The automated test suite (around 160 tests in `matches` and `users`) passes on `main`.
- Screenshots of the running application: **[TODO: add screenshots]**
- Email notifications work through the Resend API when `RESEND_API_KEY` is configured.

Limitations: no public URL, no production database, and no load testing of the 100-concurrent-users target.

---

# 2. System Design

## 2.1. Deployment View

**[TODO: upload the deployment diagram (UML) as an image.]**

Description:
- Users access the application from a PC or mobile device through a web browser over HTTP.
- The Local Sports Django project (Python, Django 6) runs on a server inside a Linux execution environment, with `pip` installing dependencies from `requirements.txt`.
- Django apps: `core`, `users`, `matches`.
- Persistence: SQLite3 database (User, Match, MatchParticipant, MatchTeamAssignment, MatchMessage, JoinRequest, Invitation, Notification, FavoritePlayer, Report).
- External services over HTTP(S): Bootstrap and fonts from CDN for styling, and the Resend API for emails.
- Configuration through a `.env` file (`RESEND_API_KEY`, `DEFAULT_FROM_EMAIL`).

## 2.2. Implementation View

**[TODO: upload the component diagram (UML) as an image.]**

Description (all requirements developed):
- **core:** site navigation, home page and base layout, including the pop-up that asks organizers for a pending match result (FR20).
- **users:** authentication (sign-up, login, logout), favorite players (FR17), user reports (FR18) and the notification interface used by `matches` (FR9.1, FR14, FR14.1).
- **matches:** match creation and editing (FR1, FR2), browsing and filtering (FR3, FR12), join requests (FR4), joining, leaving and waiting list (FR5, FR6, FR10, FR11), attendance (FR7), participant list (FR8), cancellation (FR9), history (FR13), invitations and shareable link (FR15, FR16), match result registration (FR20), match chat (FR22) and automatic team generation (FR24).
- **Resend API (external):** delivers the email notifications triggered by `matches` (FR14, FR14.1).

Changes since the previous version:
- Added to `matches`: FR20 (`RegisterMatchResult`), FR22 (`MatchChat`) and FR24 (`GenerateTeams`) interfaces. **[TODO: add FR19, FR21, FR23, FR23.1 once they are merged.]**

## 2.3. Data Model

```mermaid
erDiagram
    USER ||--o{ MATCH : organizes
    USER ||--o{ MATCH_PARTICIPANT : plays
    MATCH ||--o{ MATCH_PARTICIPANT : has
    MATCH_PARTICIPANT ||--o| MATCH_TEAM_ASSIGNMENT : "is assigned"
    MATCH ||--o{ MATCH_TEAM_ASSIGNMENT : groups
    USER ||--o{ JOIN_REQUEST : sends
    MATCH ||--o{ JOIN_REQUEST : receives
    USER ||--o{ INVITATION : "organizes and receives"
    MATCH ||--o{ INVITATION : has
    USER ||--o{ MATCH_MESSAGE : writes
    MATCH ||--o{ MATCH_MESSAGE : "has thread"
    USER ||--o{ NOTIFICATION : receives
    MATCH |o--o{ NOTIFICATION : about
    USER ||--o{ FAVORITE_PLAYER : "marks / is marked"
    USER ||--o{ REPORT : "files / receives"

    USER {
        int id PK
        string username
        string email UK
        string password
        string skill_level
        string profile_picture
        datetime created_at
    }
    MATCH {
        int id PK
        int organizer_id FK
        string title
        datetime date_time
        string location
        string skill_level
        int max_players
        string visibility
        string status
        string result
        datetime result_registered_at
        uuid invite_token UK
        boolean invite_active
        datetime created_at
        datetime updated_at
    }
    MATCH_PARTICIPANT {
        int id PK
        int match_id FK
        int player_id FK
        string status
        boolean attendance_confirmed
        datetime joined_at
        datetime updated_at
    }
    MATCH_TEAM_ASSIGNMENT {
        int id PK
        int match_id FK
        int participant_id FK
        string team
    }
    JOIN_REQUEST {
        int id PK
        int match_id FK
        int player_id FK
        string request_status
        datetime request_date
    }
    INVITATION {
        int id PK
        int match_id FK
        int organizer_id FK
        int player_id FK
        string status
        datetime created_at
    }
    MATCH_MESSAGE {
        int id PK
        int match_id FK
        int author_id FK
        string content
        datetime created_at
    }
    NOTIFICATION {
        int id PK
        int user_id FK
        int match_id FK
        string message
        boolean is_read
        datetime created_at
    }
    FAVORITE_PLAYER {
        int id PK
        int user_id FK
        int favorite_id FK
        datetime created_at
    }
    REPORT {
        int id PK
        int reporter_id FK
        int reported_user_id FK
        string reason
        string details
        datetime created_at
    }
```

Integrity rules: a player appears only once per match (`unique_match_player`); only one pending join request or invitation per player and match; a player cannot favorite or report themselves; a participant belongs to at most one team (one-to-one with `MATCH_TEAM_ASSIGNMENT`); a match result can only be `team_a`, `team_b` or `draw`.

Changes since the previous version:
- Added `MATCH_MESSAGE` (FR22) and `MATCH_TEAM_ASSIGNMENT` (FR24).
- Added `result` and `result_registered_at` to `MATCH` (FR20) and the `closed` match status (teams generated).
- **[TODO: add the ratings entity (FR21) once it is merged.]**

---

# 3. Usability Analysis

**[TODO: complete with the real results of the usability sessions. Do not publish results that were not obtained from real users.]**

Validation activities (suggested protocol — edit it to match what was actually done):
- **Participants:** at least 3–5 potential users (students who play football), who were not part of the team.
- **Tasks:** (1) sign up, (2) find a match using the filters, (3) join it, (4) create a match, (5) as organizer, generate teams and register a result.
- **What is measured:** whether the task was completed, time taken, errors, and comments. It is checked against the usability requirements of Deliverable 1: registration in under 5 minutes (UR1), search results in under 4 seconds (UR2), visual confirmation after critical actions (UR3), clear validation messages (UR4), primary tasks within five interactions (UR5) and consistent layout (UR6).

| Usability Issue | Severity (High / Medium / Low) | Improvement implemented |
|---|---|---|
| **[TODO]** | **[TODO]** | **[TODO]** |
| **[TODO]** | **[TODO]** | **[TODO]** |
| **[TODO]** | **[TODO]** | **[TODO]** |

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

---

# 5. Executive Project Infographic

**[TODO: upload the one-page infographic as an image here.]**

Content prepared for the infographic:

**1. Project overview**
- Project name: Local Sports — *Less organizing, more playing.*
- Team: Sebastián Cañón, Ismael García, Yohn Gaviria.
- Product Owner / client: **[TODO]**

**2. Problem statement**
Recreational football matches are organized through WhatsApp groups and social media. This causes confusion when finding players, confirming who will attend and tracking participants, so many matches start with missing players or take too much time to organize.

**3. Proposed solution**
Local Sports is a web application that centralizes the whole match organization process. Organizers create matches with date, place, skill level and visibility; players browse, filter and join them, or wait in a list that fills open slots automatically. Participants confirm attendance, receive notifications and chat in each match. After the game, organizers register the result, and teams can be balanced automatically with one click.

**4. System snapshot:** **[TODO: screenshot of the match detail page with teams.]**

**5. Implemented features:** match creation and editing, search and filters, join / leave, approval requests, waiting list with automatic replacement, attendance confirmation, cancellation with notifications, email notifications, invitations and shareable link, favorite players, user reports, match history, match chat, result registration and automatic team generation.

**6. Technology stack:** Python, Django, SQLite, HTML, CSS, JavaScript, Bootstrap 5, Resend (email API), Git and GitHub, Scrum.

**7. Project links:** Repository https://github.com/scanonc/Local-Sports · Deployed application: **[TODO or "not publicly deployed"]**

---

# 6. Limitations and Future Work

**Technical limitations**
- Styles and fonts are loaded from external CDNs, so the interface depends on Internet access.
- Email delivery depends on a Resend account; with a test API key, only the account owner's address receives emails.
- The chat is not real time: messages appear when the page is opened or reloaded.

**Functional limitations**
- Football only; other sports are not supported.
- Automatic teams require an even number of confirmed participants, between 6 and 40, and can only be generated before the match starts. Teams cannot be edited manually afterwards.
- Until player ratings exist (FR21), team balancing uses the same default rating for every player.
- A match result is final: once registered it cannot be corrected, and matches without generated teams cannot receive a result.
- The interface is available only in English.

**Features that were planned but not completed**
- Statistics-based match recommendations (FR25).
- Field availability when creating a match (FR26).
- Real-time chat and live match statistics (FR27, FR27.1).
- **[TODO: add any Sprint 4 requirement that is not finished (FR19, FR21, FR23, FR23.1).]**

**Future enhancements**
- Recommendations and matchmaking based on player statistics and ratings.
- Real-time chat and live match statistics.
- Public deployment with a production database and monitoring.
- Language switch (English / Spanish) and a mobile-friendly installable version (PWA).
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
| FR17 | As a player, I can **mark other players as favorites** so that I can find them easily. | When a player marks another player as a favorite, the system saves that player in the favorites list. | Done | Create the FavoritePlayer model, the toggle and list views, the favorites UI, and the tests. | Ismael García |
| FR18 | As a player, I can **report another player** so that conduct problems are recorded. | When a player reports another player, the system records the report and the selected reason. | Done | Create the Report model, the report form and view, the match-detail link, and the tests. | Ismael García |
| FR19 | As a participant, I can **add a joined match to my Google Calendar** so that I remember when and where it takes place. | When a participant selects Add to Calendar, the system generates a Google Calendar link prefilled with the match name, date, time and location. | In progress | Build the calendar link from the match data, add the button to the match detail page, and test the link. | Yohn Gaviria |
| FR20 | As a match organizer, I can **register the result of a completed match** so that the outcome is recorded. | When a match with generated teams has started and has no result, the organizer is shown a pop-up without a close button and must select the winning team or a draw. | Done | Add the result fields and migration, write the registration service, the organizer-only view and the pop-up, and the tests. | Ismael García |
| FR21 | As a participant, I can **rate other participants of a completed match** so that player skill is reflected. | When a participant views a completed match, the system allows rating other participants from 1 to 5 stars; a player cannot rate themselves and a rating cannot be edited. | In progress | Create the rating model, the rating form on the completed match page, the validations, and the tests. | Yohn Gaviria |
| FR22 | As a participant, I can **send messages in the match thread** so that the group can coordinate. | When a participant sends a message, the system publishes it in the thread of that match; only the organizer and confirmed participants can post. | Done | Create the MatchMessage model, the form and post view, the thread template, the permissions, and the tests. | Ismael García |
| FR23 | As a player, I can **view a player profile with statistics** so that I know their experience. | When a player views a profile, the system displays matches played, won, drawn and lost, and the average star rating. | To do | Compute statistics from results and ratings, build the profile view and template, and test the calculations. | **[TODO]** |
| FR23.1 | As a player, I can **see a player's skill level** so that I know their level. | When a player views a profile, the system calculates the level from the average rating: Beginner (1.0–3.0), Intermediate (>3.0–4.0), Advanced (>4.0–5.0). | To do | Implement the level calculation, display it on the profile, and test the thresholds. | **[TODO]** |
| FR24 | As a match organizer, I can **generate balanced teams automatically** so that the match is fair. | When the organizer requests team generation and confirms, the system distributes the confirmed players in the pattern A, B, B, A, A, B, B, A ordered by average rating. | Done | Add the team assignment model, the distribution service, the confirmation flow, the team display, undoing the teams if a participant leaves, and the tests. | Sebastian Cañón |

## 7.2. Weekly Meetings

The weekly meetings (what each member did last week, what they will do this week and any obstacles) are recorded in the [Weeklies](https://github.com/scanonc/Local-Sports/wiki/Weeklies) page, from Weekly 2 (27/07/2026) to Weekly 16 (3/11/2026).

Meetings with the Product Owner and follow-up activities with project managers: **[TODO: list dates and a short summary, or state that there were none.]**

## 7.3. Retrospective

**[TODO: hold the Sprint 4 retrospective after the Sprint Review and edit this proposal with the whole team.]**

**What should we continue doing? (Best practices)**
- Small branches and pull requests per requirement, reviewed by the Scrum Master.
- Writing automated tests together with each requirement (the suite has around 160 tests).
- Keeping the wiki, weeklies and diagrams up to date as requirements are built.

**What should we start doing? (Process improvements)**
- Running the full test suite after every merge into `main`, not only on the feature branch.
- Coordinating changes to shared files (`models.py`, `views.py`, `match_detail.html`) before the sprint review to avoid merge conflicts.
- Agreeing early on scope changes and on rules for edge cases (for example, what "completed match" means) so that dependent requirements are not blocked.

**What should we stop doing? (Process problems and bottlenecks)**
- Leaving bug fixes unnoticed until late in the sprint, such as the validation of past matches and the login check in the edit view, which were found while testing.
- Waiting for dependent requirements (FR24 before FR20) without agreeing on an order and an owner at the start.

---

# 8. Sprint Review

**1. Demo of functionality by member**

| Member | Requirements | What is shown |
|---|---|---|
| Sebastián Cañón | FR24 | The organizer generates balanced teams (A, B, B, A, A, B, B, A) after confirming the action. |
| Ismael García | FR20, FR22 | The organizer registers the result of a finished match from the pop-up that cannot be closed; participants exchange messages in the match chat. |
| Yohn Gaviria | FR19, FR21 | Google Calendar link for a joined match; star ratings between participants. |

**Deployed application:** **[TODO: URL, or "the demo is run locally"]**

*The review is made during class time.*
