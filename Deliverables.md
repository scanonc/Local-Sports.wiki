# Deriverable 1 - Local-Sports

# 1. Introduction

## 1.1 Product Perspective

Local Sports is a lightweight web application designed to help people organize and participate in recreational sports matches more efficiently. The platform allows users to create matches, join existing ones, coordinate schedules, confirm attendance, and manage participants from a single place, replacing the inefficient use of WhatsApp groups and social media.

The application is developed using **Python**, **Django**, and **Bootstrap**, following an agile development process based on **Scrum**. Future versions will include a **statistics-based matchmaking system** capable of recommending compatible matches according to player preferences and historical participation.

| Item | Description |
|------|-------------|
| **Deployment context** | Runs in any Python 3.12 environment using Django. It can be deployed locally or inside a Docker container. |
| **System interfaces** | Responsive web application accessible through modern web browsers. |
| **User interfaces** | HTML, CSS, JavaScript, and Bootstrap responsive interface. |
| **Hardware interfaces** | Desktop computers, laptops, tablets, and smartphones with Internet access. |
| **Software interfaces** | Django framework, PostgreSQL (production), SQLite (development), Git, and GitHub. |
| **Communication interfaces** | HTTP/HTTPS protocol. |
| **Memory** | Designed to operate with less than 300 MB RAM and minimal disk usage during the MVP stage. |
| **Operations** | Users interact with the platform through a web browser to create, manage, and participate in sports matches. |
| **Site adaptation requirements** | Compatible with modern browsers such as Chrome, Firefox, Edge, and Safari. |

---

## 1.2 Product Functions

- User registration and authentication.
- Create recreational sports matches.
- Configure match details (sport, date, time, location, number of players, and skill level).
- Browse available matches.
- Filter matches by date, location, and skill level.
- Join and leave matches.
- Accept or reject join requests.
- Confirm attendance before a match.
- View the list of participants.
- Cancel matches.
- Manage waiting lists for full matches.
- Receive automatic replacement suggestions.
- View player profiles.
- Receive notifications about match updates.
- View match history.
- Future statistics-based matchmaking recommendations.

---

## 1.3 User Characteristics

The primary users of Local Sports are people who regularly participate in recreational sports and need an easy and organized way to coordinate matches.

Typical users include:

- University students.
- Amateur athletes.
- Groups of friends.
- Community sports players.
- Match organizers (captains).

Users are expected to have basic knowledge of web browsing and mobile or desktop applications. No technical expertise is required.

---

## 1.4 Limitations

| Item | Description |
|------|-------------|
| **Security** | Only the information required for user authentication and match organization is stored. Passwords are encrypted and CSRF protection is enabled. |
| **Connectivity** | An Internet connection is required to access the application and synchronize match information. |
| **Scope** | The MVP focuses on organizing recreational sports matches. Statistics-based matchmaking, advanced analytics, and third-party integrations are planned for future iterations. |
| **Performance** | Designed to support approximately 100 concurrent users during the MVP stage with fast response times under normal usage conditions. |
| **Sports supported** | The first release focuses on football (soccer). Additional sports will be incorporated in future versions. |
| **External integrations** | No payment systems or sports facility reservation services are included in the MVP. |