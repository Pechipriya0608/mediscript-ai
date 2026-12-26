# Mediscript – Software Requirements Specification

## 1. Introduction

Mediscript is an AI-powered prescription recognition and medication management system. It uses image processing, OCR, and NLP to convert handwritten prescriptions into structured digital records.

The system supports receptionists, healthcare professionals, administrators, and patients through role-based access.

## 2. Functional Requirements

### FR01 – User Authentication
The system shall allow authorized users to log in securely.

### FR02 – Role-Based Access
The system shall provide separate permissions for Admin, Receptionist, Doctor/Pharmacist, and Patient roles.

### FR03 – Patient Registration
The receptionist or authorized admin shall be able to register patients and access their records according to permissions.

### FR04 – Prescription Upload
The receptionist shall be able to upload prescription images (JPG, PNG) and PDF files.

### FR05 – Image Preprocessing
The system shall process uploaded prescription images using OpenCV to improve image quality for OCR.

### FR06 – OCR Recognition
The system shall recognize handwritten prescription text using OCR and deep-learning models.

### FR07 – Medication Information Extraction
The system shall attempt to extract:
- Medicine name
- Dosage
- Frequency
- Duration
- Food timing

### FR08 – Uncertainty Detection
The system shall flag unclear text and uncertain medication information for professional review.

### FR09 – Prescription Review and Verification
The receptionist shall review OCR text against the original prescription and correct clear transcription errors. Unclear clinical instructions shall be referred to an authorized doctor or pharmacist for verification.

### FR10 – Medication Information Assistant
The system shall display medication reference information from trusted sources. It shall not independently prescribe medicines or recommend dosage changes.

### FR11 – Medication Reminders
The system shall generate reminders only from professionally verified medication instructions.

### FR12 – Intake Tracking
The patient shall be able to record medication status as Taken, Missed, or Skipped.

### FR13 – Prescription History
The system shall maintain authorized access to previous prescription records.

### FR14 – Admin Management
The admin shall manage user accounts, receptionist access, and approved reference information.

### FR15 – Notification Support
The system shall support medication reminders and notification preferences.

## 3. Non-Functional Requirements

### NFR01 – Security
The system shall protect user accounts and medical records through authentication and role-based authorization.

### NFR02 – Privacy
Patient information shall only be accessible to authorized users.

### NFR03 – Usability
The application shall provide a simple and understandable interface for patients and receptionists.

### NFR04 – Performance
The system shall process uploaded prescriptions within a reasonable time.

### NFR05 – Reliability
The system shall preserve prescription records and avoid activating reminders from unverified instructions.

### NFR06 – Compatibility
The application shall support desktop and mobile web browsers.

### NFR07 – Maintainability
The application shall use separate frontend, backend, database, and AI/ML modules.

### NFR08 – Scalability
The architecture shall support future increases in users and prescription records.

## 4. User Categories

| User | Main Responsibility |
|---|---|
| Admin | Manage users and system information |
| Receptionist | Register patients and upload prescriptions |
| Doctor/Pharmacist | Verify unclear medical instructions |
| Patient | View prescriptions and manage reminders |

## 5. System Constraints

- OCR accuracy may vary depending on handwriting and image quality.
- AI extraction must not be treated as clinical confirmation.
- Unclear medication instructions require professional verification.
- Medication reminders must only use verified instructions.
- Medical records must be protected from unauthorized access.

## 6. Expected Outcome

The system is expected to reduce manual prescription data entry, organize medication information, and help patients