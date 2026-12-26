# Mediscript – System Workflow

## 1. System Overview

Mediscript follows a workflow involving prescription upload, image preprocessing, OCR recognition, AI-based information extraction, professional verification, and medication reminder generation.

## 2. Complete System Workflow

### Step 1 – User Login
Users log in using their registered credentials. The system provides access according to their assigned roles.

### Step 2 – Patient Registration or Selection
The receptionist registers a new patient or selects an existing patient record.

### Step 3 – Prescription Upload
The receptionist uploads the doctor's prescription as a JPG, PNG, or PDF file.

### Step 4 – Image Preprocessing
The uploaded prescription is processed using OpenCV.

Processing may include:
- Image resizing
- Noise reduction
- Image rotation correction
- Contrast enhancement
- Image quality improvement

### Step 5 – Handwritten OCR Recognition
The OCR engine processes the prescription image and converts recognized handwriting into digital text.

Possible models:
- PaddleOCR
- TrOCR

### Step 6 – AI-Based Information Extraction
The NLP module attempts to identify:
- Medicine name
- Dosage
- Frequency
- Duration
- Food timing

The extracted information is organized into structured records.

### Step 7 – Uncertainty Detection
The system identifies unclear or uncertain text and marks it for review.

An OCR confidence score indicates recognition uncertainty; it does not establish medical correctness.

### Step 8 – Receptionist Review
The receptionist compares the extracted text with the original prescription and corrects clear transcription errors.

The receptionist must not independently decide unclear medicine names, dosages, or medical instructions.

### Step 9 – Professional Verification
Unclear clinical instructions are referred to an authorized doctor or pharmacist.

Only professionally verified medication instructions can proceed to reminder creation.

### Step 10 – Medication Reminder Generation
The system creates a medication schedule using verified instructions and the patient's reminder preferences.

### Step 11 – Patient Dashboard
The patient can:
- View verified prescriptions.
- View medication schedules.
- Receive reminders.
- Track medication intake.
- View prescription history.

### Step 12 – History and Monitoring
Authorized users can access relevant prescription records and system activity according to their permissions.

## 3. Workflow Summary

Receptionist Login  
↓  
Select or Register Patient  
↓  
Upload Prescription  
↓  
Image Preprocessing  
↓  
OCR Recognition  
↓  
AI/NLP Information Extraction  
↓  
Uncertainty Detection  
↓  
Receptionist Review  
↓  
Professional Verification (when required)  
↓  
Verified Prescription Storage  
↓  
Medication Reminder Generation  
↓  
Patient Dashboard and Intake Tracking

## 4. Important System Rule

No medication reminder shall be activated from unclear or unverified medical instructions. AI supports prescription digitization but does not replace a healthcare professional.