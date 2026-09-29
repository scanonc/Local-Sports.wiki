# 1. Architecture Y Data

## 1.1 Deployment Diagram
<img width="1272" height="646" alt="Despliegue-V2" src="https://github.com/user-attachments/assets/70f9d913-d31c-4f01-96a9-3b5faf229b1b" />

### Description:
* Users access the app from PC/mobile via a web browser over HTTP.
* The Local Sports Django project runs on a server, inside a Linux execution environment.
* OS-level tools: Python, Git, pip. Project dependencies are installed from requirements.txt.
* Apps: core, users, matches.
* Persistence: SQLite3, holding User, Match, Match_Participant, Join_Request,Favorite, Report, Invitation.
* External dependency over HTTP: Bootstrap CDN for styling.

### Changes:
* Update the execution environment from Windows to Linux.
* Added three new tables to the SQLite3 database to support the Sprint 3 features: Favorite, Report, Invitation.

---

## 1.2 Component Diagram
<img width="1272" height="646" alt="Componentes-V2" src="https://github.com/user-attachments/assets/be033fd7-251b-4e65-989e-6c19feb30878" />

### Description:
* core: Manages site navigation, homepage (FR0), and general core layouts.
* user: Handles authentication (Signup, Login, Logout) (FR1), modules for managing favorite players (FR17) and reporting users (FR18), exposes the notification interface consumed by matches (FR14, FR14.1).
* matches: Manages match creation (FR1, FR2), browsing/filtering (FR3, FR12), joining and waiting lists (FR5, FR10), leaving matches (FR6, FR11), attendance confirmation (FR7), participant lists (FR8), match cancellation (FR9), match history (FR13), player invitations (FR15), and shareable link generation (FR16).

### Changes:
* Added FR17 FavoritePlayers and FR18 ReportUsers interfaces to users.
* Added FR13 MatchHistory, FR15 InvitePlayers, and FR16 GenerateInviteLink interfaces to matches.
* Split the single FR14 Notification dependency into two explicit notification interfaces on users (FR14 NotificationMatchUpdates and FR14.1 Notification MatchCancellation) both consumed by matches, reflecting that update and cancellation now trigger notifications independently.

## 1.3 Data Model
<img width="1467" height="869" alt="DataModel-V2 drawio" src="https://github.com/user-attachments/assets/c573f3ac-1cc0-4ce7-8984-25b61a6efebe" />

### Description:
* User: id, username, email, password, skill_level, profile_picture, created_at.
* Match: id, title, date_time, location, skill_level, max_players, visibility, status, created_at, updated_at, FK organizer, and now invite_token, invite_active.
* MatchParticipant: id, status, attendance_confirmed, joined_at, updated_at, FK match, FK player.
* JoinRequest: id, request_date, request_status, FK player, FK match.
* Notification: id, message, is_read, created_at, FK user, FK match.
* Favorite: id, created_at, FK user, FK favorite_user_id.
* Report: id, reason, description, created_at, FK user, FK reported_user_id.
* Invitation: id, status, created_at, FK user, FK match.

### Relationships
* User 1..N Match (as organizer)
* User 1..N MatchParticipant --- Match 1..N MatchParticipant
* User 1..N JoinRequest --- Match 1..N JoinRequest
* User 1..N Notification --- Match 1..N Notification
* User 1..N Invitation --- Match 1..N Invitation
* User 1..N Favorite
* User 1..N Report

### Changes:
* Added invite_token and invite_active fields to Match to support shareable invite links (FR16).
* Added Favorite entity to support marking other players as favorites (FR17).
* Added Report entity to support reporting other players with a reason and description (FR18).
* Added Invitation entity linking Match and User to support organizer-driven player invitations (FR15).

---

# 2. Corporate Image

(Fotos)

- Name:
- Palette:
- Slogan: