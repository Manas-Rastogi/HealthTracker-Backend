# Hemophilia Care Connect

A platform that connects hemophilia patients, NGOs and hospitals, so patients can quickly find where clotting factor is available and who can help.

## The Problem

Clotting factor (Factor VIII and IX) is available only in a limited number of cities and hospitals. During a bleed, patients often lose critical time because information is scattered:

- Patients do not know which hospital currently has Factor VIII or IX.
- There is no easy way to find active NGOs in a city.
- Patients cannot check whether the vials they need are in stock.
- There is no simple tool to estimate the dose for a bleed.
- In an emergency, there is no single place to reach hospitals and NGOs together.

## Features

| Feature | What it does |
| --- | --- |
| **Hospital factor availability** | Search hospitals by city or region and see the stock of Factor VIII, Factor IX, DDAVP and more, as updated by the hospital. |
| **NGO directory** | Browse NGOs by city and send them a direct message for support. |
| **Dose calculator** | Enter weight, hemophilia type (A or B), factor type (VIII or IX) and bleed severity (minor, moderate, major). Returns the estimated IU, the number of vials, and a suggested mix of 250, 500 or 1000 IU vials. |
| **Patient requests** | Share your situation with hospitals and NGOs in one request. |
| **NGO registration and dashboard** | Register an NGO, manage city-wise coverage, and respond to patient requests. |

> **Medical disclaimer:** The dose calculator gives an estimate only. Always confirm the dose with your treating doctor or hemophilia treatment centre.

## How It Works

```mermaid
graph LR
    P[Patient] -->|Submits request| PL[Platform]
    PL -->|Matches by city| NGO[NGO]
    PL -->|Checks stock| H[Hospital]
    NGO -->|Support and guidance| P
    H -->|Factor availability| P
    PL -->|Dose estimate| P
```

## User Roles

| Role | Can do |
| --- | --- |
| Patient | Search hospitals, contact NGOs, use the dose calculator |
| NGO | Register, manage coverage, respond to patient requests |
| Hospital | Update factor stock, respond to queries |
| Admin | Manage the whole platform |

## Tech Stack

- **Backend:** Java 17, Spring Boot
- **Database:** MongoDB
- **Authentication:** JWT, OAuth2
- **DevOps:** Docker, GitHub Actions CI/CD

## Getting Started

**Prerequisites:** Docker and Docker Compose.

```bash
git clone https://github.com/Manas-Rastogi/hemophilia-care-connect.git
cd hemophilia-care-connect
docker-compose up --build
```

## Contributing

Contributions are welcome.

```bash
git checkout -b feature/YourFeature
git commit -m "Add YourFeature"
git push origin feature/YourFeature
```

Then open a Pull Request.

## Vision

Every hemophilia patient gets factor therapy on time, and hospitals and NGOs work together through one connected system.

## Author

Built by [Manas Rastogi](https://github.com/Manas-Rastogi) (Java, Spring Boot, Docker, MongoDB).

If this project is useful to you, please give it a star.

