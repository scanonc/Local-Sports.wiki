# 1 Architecture y Data

## 1.1 Deployment Diagram
<img width="1085" height="464" alt="image" src="https://github.com/user-attachments/assets/4867d538-175b-46da-9973-68d8e523b46d" />

## 1.2 Component Diagram
<img width="542" height="629" alt="image" src="https://github.com/user-attachments/assets/83e205cd-ce9b-456d-9888-1498ab93a4de" />


## 1.3 Data Model
<img width="1040" height="572" alt="Data" src="https://github.com/user-attachments/assets/a4e0d36d-189d-47a8-b2b0-c4da4e35a648" />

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

### References
* AI tools were utilized during the development of this project. GitHub Copilot was leveraged for assistance with code execution and syntax generation, while Claude was used to support the structuring and ideation of system requirements and documentation.
***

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

***

# 5. Project management

## Continue
-
-
-

## Start
-
-
-

## Stop
-
-

