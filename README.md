# AidTrack – Humanitarian Aid Distribution Management System

A Flutter-based Humanitarian Aid Distribution Management System with Machine Learning-Based Household Vulnerability Classification, developed to support Local Government Unit (LGU) operations in Cabadbaran City, Agusan del Norte, including household management, vulnerability assessment, beneficiary review, and aid distribution monitoring.

## Project Overview

AidTrack is a humanitarian aid management application designed to help LGU personnel organize household information, assess socioeconomic conditions, classify household vulnerability, manage beneficiary eligibility, and record aid distribution activities.

The system integrates a Random Forest machine learning model trained using the Philippine Statistics Authority (PSA) 2022 Annual Poverty Indicators Survey (APIS) public-use household dataset for the CARAGA Region.

## Technologies Used

- **Frontend:** Flutter (Dart)
- **Backend:** Python FastAPI
- **Database:** PostgreSQL
- **Machine Learning:** Random Forest Classifier (Scikit-learn)
- **Authentication:** JWT Authentication with Email OTP
- **API Architecture:** RESTful API

## Main Features

### Admin
- Dashboard
- User Management
- Staff Account Invitation
- Administrative Reports

### LGU Staff
- Dashboard
- Household Registration
- Household Assessment
- Vulnerability Classification
- Beneficiary Management
- Aid Distribution
- Reports
- Account Settings

## Machine Learning Integration

AidTrack uses a Random Forest Classifier to predict household vulnerability based on 46 household-related indicators derived from PSA APIS 2022.

The model classifies households into three categories:

- Low Vulnerability
- Medium Vulnerability
- High Vulnerability

The classification results support LGU staff during beneficiary eligibility review. Machine learning predictions do not automatically approve or reject households for assistance.

The model was evaluated using a held-out test dataset. Its training targets are researcher-defined proxy vulnerability labels rather than verified LGU eligibility decisions.

## System Workflow

1. An LGU staff member registers a household.
2. The staff completes the household assessment.
3. The Random Forest model generates a vulnerability classification.
4. LGU staff reviews the household's beneficiary eligibility.
5. Approved beneficiaries can be selected for aid distribution.
6. Distribution transactions are recorded and monitored.
7. Reports summarize household, classification, beneficiary, and distribution information.

## Installation and Setup

### Prerequisites

- Flutter SDK and Dart
- Python and required backend dependencies
- PostgreSQL
- Git
- VS Code or another supported development environment

### Backend

Navigate to the backend directory:

```powershell
cd backend
```

Configure the required environment variables and PostgreSQL database connection.

Install the backend dependencies in the project's Python virtual environment.

Start FastAPI:

```powershell
.\.venv\Scripts\python.exe -m uvicorn main:app --reload
```

Backend address:

`http://127.0.0.1:8000`

API documentation:

`http://127.0.0.1:8000/docs`

### Flutter Web

Open another terminal and navigate to the frontend:

```powershell
cd frontend
flutter pub get
flutter run -d chrome --web-port=5000
```

Frontend address:

`http://localhost:5000`

The backend must be configured to allow requests from the frontend origin.

### Android Mobile

The application can also be developed and tested using Flutter on an Android device. A device-accessible FastAPI backend address must be configured for mobile testing.

## Security

AidTrack implements authentication, role-based authorization, password protection, email OTP verification, and input validation to help protect application access and records.

Public self-registration is not available. Staff account registration follows an administrator invitation process.

## Dataset Source

Philippine Statistics Authority (PSA) – Annual Poverty Indicators Survey (APIS) 2022, CARAGA Region XIII.

The machine learning model is intended for research and decision support. Its predictions require human review and should not be treated as verified eligibility determinations.

## Project Purpose

AidTrack was developed as an academic information technology project to demonstrate the integration of mobile and web development, database management, backend APIs, authentication, and machine learning in humanitarian aid distribution management.