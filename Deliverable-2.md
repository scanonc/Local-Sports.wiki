# 1 Architecture y Data

## 1.1 Deployment Diagram
<img width="1071" height="479" alt="image" src="https://github.com/user-attachments/assets/1bd30842-57df-4d46-b47e-fad46266a613" />

## 1.2 Component Diagram
<img width="771" height="630" alt="image" src="https://github.com/user-attachments/assets/068eea37-df8d-4e46-83c3-ec0bbdf38fda" />

## 1.3 Data Model
<img width="910" height="872" alt="Data" src="https://github.com/user-attachments/assets/9957a1bb-9611-41c4-b35d-b3915aa86e87" />


***

# 2. Mockups

## 2.1 Match Details and Attendance Confirmation (FR7, FR8)
**Role:** Registered Participant
* **What:** The main content group displays match metadata and the list of registered participants.
* **Where:** Information is structured in a centered Bootstrap card, with the participant roster located directly below the match details. 
* **How:** The user interacts via a green primary "Confirm attendance" button. Upon clicking, the system dynamically updates their status to "Attendance confirmed" in the list below without requiring a full page reload.

<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/1f844bc1-5405-41fc-bf67-11b46b5228b6" />


## 2.2 Cancel Football Match (FR9)
**Role:** Match Organizer
* **What:** A destructive action flow and a confirmation modal overlay.
* **Where:** The "Cancel match" button is located in the action area of the match details. The confirmation prompt is a centered modal overlaying the main interface.
* **How:** The organizer triggers the flow using a red outline button. To prevent accidental deletions, a modal requires explicit confirmation before processing the cancellation and notifying participants.

<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/da9abf1c-76e1-40f6-85eb-441689b5f107" />


## 2.3 Join Waiting List (FR10)
**Role:** Standard Player
* **What:** A capacity warning and the waiting list enrollment action.
* **Where:** Located within the main match details card, replacing the standard "Join match" action when capacity is at 100%.
* **How:** The user receives a clear visual warning that the match is full. By clicking the blue "Join waiting list" button, the system registers the request and displays inline green feedback showing their exact queue position.

<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/9a15c55a-f52b-40e3-a128-510a2199cf1c" />

## 2.4 Available Slot Assignment (FR11)
**Role:** Waitlisted Player / System View
* **What:** Participant rosters split into active players and the waiting list, alongside system status alerts.
* **Where:** Structured as two distinct list groups below the main match data. System feedback is displayed as an alert banner at the top of the interface.
* **How:** When a confirmed player leaves, the system automatically assigns the slot to position #1. The interface reflects this via a blue informational banner and a status update in the participant list, ensuring the process is transparent.

<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/8524251b-47fd-41da-a0f7-77bf5c62fb4d" />

## 2.5 Filter Football Matches (FR12)
**Role:** Any Logged-in User
* **What:** Filtering parameters (Date, Location, Skill level) and the catalog of available matches.
* **Where:** The filter block is positioned at the top of the view for immediate access, with the resulting match cards displayed in a responsive grid below.
* **How:** Users define parameters using dropdown selectors and execute the search via the "Apply filters" button. The grid dynamically updates to show matches matching the criteria. If no matches match the criteria, a clean empty state message is rendered.

<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/57c3ec5a-ec81-4ff4-b1cd-7b33d1855562" />

---

# 3. Repository
### Link:
https://github.com/[scanonc/Local-Sports](https://github.com/scanonc/Local-Sports)

### Default branch:
main.

### Work branches:
feature/name, fix/name

### Pull Requests:
is required 1 review by the Scrum Master

***

# 4. Video

https://youtu.be/uVFR4XDUL48

***

# 5. Project management

## Retrospective
### Continue
- Continue using GitHub branches and pull requests to organize and review changes.
- Continue dividing the requirements among team members to work in parallel.
- Continue testing implemented functionalities before integrating them into the main branch.

### Start
- Start conducting short team reviews of completed functionalities before merging them.
- Start tracking the progress of each requirement more consistently during the sprint.

### Stop
- Stop relying only on individual testing before merging changes.
- Stop leaving integration and testing until the end of the sprint.
  
