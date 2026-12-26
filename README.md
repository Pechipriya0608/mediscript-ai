# Mediscript – Intelligent Prescription Analysis and Medication Assistant

## 1. Project Overview

Mediscript is an AI-powered prescription recognition and medication management system. It aims to convert handwritten medical prescriptions into digital records using Optical Character Recognition (OCR), image processing, and Natural Language Processing (NLP).

The system extracts medication information such as medicine names, dosage, frequency, duration, and food timing. Unclear or uncertain medical instructions are flagged for professional verification before medication reminders are activated.

## 2. Main Objectives

- Digitize handwritten medical prescriptions.
- Extract medication details using OCR and AI.
- Identify uncertain or unclear prescription information.
- Support professional verification of medication instructions.
- Generate medication reminders from verified prescriptions.
- Help patients track their medication schedules.
- Maintain prescription history securely.

## 3. User Roles

### Admin
- Manage receptionists and patient accounts.
- Manage medicine reference information.
- Monitor system activities.

### Receptionist
- Register or select patients.
- Upload doctor-prescribed images or PDF files.
- Review OCR-generated text against the original prescription.
- Correct clear transcription errors.
- Forward unclear medical instructions for professional verification.

### Doctor / Pharmacist
- Review unclear medication instructions.
- Verify medication details before reminders are activated.

### Patient
- View verified prescriptions.
- View medication schedules.
- Receive medication reminders.
- Track medication intake.
- View prescription history.

Patients cannot upload or edit prescriptions.

## 4. Main Features

- Prescription image and PDF upload.
- Image preprocessing using OpenCV.
- Handwritten text recognition using OCR and deep learning.
- Medicine and dosage information extraction.
- Uncertainty and confidence detection.
- Professional verification workflow.
- Medication information assistant.
- Medication reminders and notifications.
- Patient dashboard.
- Admin dashboard.
- Prescription history.
- Intake tracking and refill support.

## 5. Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js |
| Backend | Python Flask |
| Database | MongoDB Atlas |
| Image Processing | OpenCV |
| OCR | PaddleOCR / TrOCR |
| AI and NLP | Python Transformers |
| Authentication | JWT |
| Notifications | Firebase Cloud Messaging |
| Deployment | Vercel / Render |

## 6. Project Structure

- `frontend/` – React application.
- `backend/` – Flask API and application logic.
- `ai-ml/` – OCR, preprocessing, and NLP modules.
- `docs/` – Project documentation.
- `tests/` – Application and model tests.

## 7. Important Safety Principle

Mediscript does not prescribe medicines or independently determine the correct dosage. AI-generated extraction is only an assistance feature. Unclear medical instructions must be reviewed by an authorized doctor or pharmacist before a medication schedule is activated.

## 8. Project Status

Currently in Phase 1 – Research and Requirements Analysis.
