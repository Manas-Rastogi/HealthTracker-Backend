Hemophilia Care Connect

Connecting Hemophilia Patients, NGOs and Hospitals

Hemophilia Care Connect is a healthcare support platform designed to help hemophilia patients find treatment centres, check reported clotting factor availability, and connect with NGOs and hospitals.

The main goal is to reduce the time patients spend searching for treatment-related information, especially when they need Factor VIII or Factor IX.

The Problem

Hemophilia patients often face difficulties finding reliable information about clotting factor availability.

Some common challenges include:

- Patients do not know which nearby hospitals provide Factor VIII or Factor IX.
- Hospital stock information is scattered across different sources.
- Patients and families struggle to find relevant NGOs for assistance.
- Availability information may become outdated.
- During emergencies, patients need a faster way to identify hospitals and support organisations.

Proposed Solution

Hemophilia Care Connect aims to bring patients, NGOs and hospitals together through one connected platform.

The platform focuses on hospital discovery, factor stock information, patient assistance and NGO connectivity.

Key Features

Feature| Description
Hospital Directory| Find haemophilia treatment centres by city and location.
Factor Availability| View reported Factor VIII and Factor IX stock information.
NGO Directory| Find NGOs that provide haemophilia-related support.
Patient Assistance| Submit requests for assistance to hospitals and NGOs.
Dose Calculator| Provides an estimated calculation based on entered parameters, subject to specialist verification.
NGO Dashboard| Allows NGOs to manage their coverage and patient requests.

Dataset and Research

This project includes a "data.csv" file containing 17 stock observations collected from the provided hospital stock records for:

Maharana Pratap Jila Sanyukt Chikitsalaya, Bareilly, Uttar Pradesh.

The dataset covers October to December 2026.

Data Sources

1. Hospital stock letters submitted to the State Nodal Officer, Hemophilia, SGPGI Lucknow.
2. Hospital pharmacy availability messages.

Information Recorded

- Hospital name
- City
- Factor type (VIII / IX)
- Vial size
- Received quantity
- Spent quantity
- Reported balance
- Demand sent
- Pharmacy-reported quantity
- Date and source of information

Dataset Limitations

- The current dataset contains 17 observations, not 20.
- All 17 observations relate to one hospital.
- Historical stock records and pharmacy messages are recorded separately.
- Some pharmacy messages do not specify vial size or quantity units.
- Historical balances must not be treated as current live inventory.
- Additional records require independent verification.

See ""data.csv"" (data.csv) for the structured dataset.

How It Works

graph LR
    P[Patient] -->|Submits Request| PL[Platform]
    PL -->|Matches by City| NGO[NGO]
    PL -->|Checks Reported Stock| H[Hospital]
    NGO -->|Support and Guidance| P
    H -->|Availability Information| P
    PL -->|Dose Estimate| P

User Roles

Role| Responsibilities
Patient| Search hospitals, contact NGOs and request assistance.
NGO| Manage city coverage and respond to patient requests.
Hospital| Provide and update factor stock information.
Admin| Manage platform users and operations.

Technology Stack

- Programming Language: Java 17
- Backend Framework: Spring Boot
- Database: MongoDB
- Authentication: JWT, OAuth2
- Containerization: Docker

Getting Started

Prerequisites

- Java 17
- Docker
- Docker Compose
- MongoDB configuration, if running without the provided container setup

Installation

Clone the repository:

git clone https://github.com/Manas-Rastogi/hemophilia-care-connect.git

Navigate to the project directory:

cd hemophilia-care-connect

Build and run using Docker Compose:

docker-compose up --build

Refer to the project configuration for required environment variables and services.

Medical Disclaimer

This platform is intended to provide healthcare-related information and assistance.

Stock information may be outdated or unverified. Patients should always contact the hospital before travelling or making treatment decisions.

The dose calculator is not a substitute for medical advice. Factor dosage and treatment decisions must be made by a qualified haemophilia specialist.

Future Improvements

- Hospital-side stock updates with timestamps.
- Verification of hospital inventory information.
- Expansion of the treatment centre database.
- More NGO partnerships.
- Emergency assistance notifications.
- Improved patient request tracking.

Vision

Our vision is to make haemophilia treatment information more accessible and help patients connect with hospitals and NGOs without unnecessary delays.

Every patient deserves timely access to treatment and support.

Author

Manas Rastogi

Java Developer | Backend Development

GitHub: https://github.com/Manas-Rastogi

Contributions and suggestions are welcome.
