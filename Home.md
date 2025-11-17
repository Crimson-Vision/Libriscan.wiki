# LibriScan User Manual (Draft)

## Table of Contents

1. Introduction
  - 1.1 Overview
  - 1.2 Objectives and Benefits
  - 1.3 Intended Audience
2. System Requirements
  - 2.1 Hardware and Software Prerequisites
  - 2.2 Hosting and Deployment
3. Installation and Setup
  - 3.1 Cloning the Repository
  - 3.2 Creating and Activating a Virtual Environment
  - 3.3 Installing Dependencies
  - 3.4 Database Migrations and Initial Data Loading
  - 3.5 Creating a Superuser
  - 3.6 Running the Development Server
  - 3.7 Docker Deployment (Recommended for Production)
4. User Roles and Access Control
  - 4.1 Role Types and Permissions
  - 4.2 Assigning Roles
5. User Interface Overview
  - 5.1 Admin Portal
  - 5.2 Main Dashboard
  - 5.3 Navigation and Styling
6. Workflow Guide
  - 6.1 Document Upload
  - 6.2 Image Preprocessing
  - 6.3 Text Recognition and Confidence Scoring
  - 6.4 Quality Review (QA)
  - 6.5 Document Assembly
  - 6.6 Metadata Extraction
  - 6.7 Publishing to Digital Systems
7. Advanced Features
  - 7.1 Error Flagging and Confidence Indicators
  - 7.2 Metadata Management
  - 7.3 Integration with External Systems (e.g., Omeka)
8. Troubleshooting and Support
  - 8.1 Common Issues
  - 8.2 Error Messages and Resolutions
  - 8.3 Contacting Support
9. Security and Best Practices
  - 9.1 Data Privacy and Encryption
  - 9.2 Backup and Maintenance
10. Appendices
  - 10.1 Glossary
  - 10.2 External Dependencies
  - 10.3 Sample Workflow Example

## 1. Introduction

### 1.1 Overview
LibriScan is a historical document text extraction system designed for organizations like the Amesbury Public Library (APL) to digitize and transcribe scanned documents, such as historical house deeds. It automates optical character recognition (OCR) and handwritten text recognition (HTR) while providing tools for human review to ensure accuracy. The system integrates with existing digital asset management platforms, enabling full-text search and metadata querying for improved accessibility and preservation.

This manual provides step-by-step guidance for installing, configuring, and using LibriScan. It is based on the system's architecture, which includes Django for the backend, Tailwind CSS and daisyUI for styling, and integrations with services like AWS Textract for text extraction.

### 1.2 Objectives and Benefits
- **Primary Objectives:** Automate transcription of printed and handwritten text, extract metadata (e.g., dates, names, addresses), and integrate with library catalogs for searchable access.
- **Benefits:** Reduces manual handling of fragile documents, saves staff time (targeting an 80% reduction in processing time), improves accuracy through confidence scoring, and enhances public access to historical records.

### 1.3 Intended Audience
This manual is for:
- Library staff (e.g., librarians, reviewers) performing day-to-day tasks like uploading and reviewing documents.
- Administrators and IT personnel handling setup, user management, and maintenance.
- End-users (e.g., patrons) searching digitized collections (limited to read-only access via integrated systems).

## 2. System Requirements

### 2.1 Hardware and Software Prerequisites
- **Operating System:** macOS, Linux, or Windows.
- **Python:** Version 3.8 or higher.
- **Database:** SQLite (default for small setups) or PostgreSQL/MySQL for larger deployments.
- **Browser:** Modern web browser (e.g., Chrome, Firefox) for the interface.
- **Dependencies:** Listed in `requirements.txt` (e.g., Django, Gunicorn).
- **Optional:** Docker for containerized deployment; AWS account for Textract/Comprehend integration.

### 2.2 Hosting and Deployment
LibriScan is designed for cloud hosting (e.g., AWS EC2, LightSail, or Fargate) but can run locally. Estimated AWS costs: $10–$50/month for low-usage setups. Use HTTPS via Let’s Encrypt for secure access.

## 3. Installation and Setup

### 3.1 Cloning the Repository
Checkout the `stage` branch:
```
git checkout stage
cd libriscan
```

### 3.2 Creating and Activating a Virtual Environment
Using venv (recommended):
```
python -m venv venv
source venv/bin/activate  # macOS/Linux
.\venv\Scripts\activate   # Windows
```
Or using conda:
```
conda create -n libriscan python=3.8
conda activate libriscan
```

### 3.3 Installing Dependencies
```
pip install -r requirements.txt
```

### 3.4 Database Migrations and Initial Data Loading
```
python manage.py migrate
python manage.py loaddata orgs
python manage.py loaddata collections
python manage.py loaddata consortiums
python manage.py loaddata docs
python manage.py loaddata memberships
python manage.py loaddata series
# Load data for all other fixtures in biblios/fixtures
```

### 3.5 Creating a Superuser
```
python manage.py createsuperuser
```

### 3.6 Running the Development Server
```
python manage.py runserver
```
Access at `http://127.0.0.1:8000`.

### 3.7 Docker Deployment (Recommended for Production)
LibriScan is delivered as a Docker container. Use Docker Compose to orchestrate the stack (including Gunicorn, Caddy/Nginx, and database). Pull the image from Docker Hub and run:
```
docker-compose up
```
Configure environment variables for API keys (e.g., AWS Textract).

## 4. User Administration Guide

This guide walks administrators through creating new user accounts and assigning user roles in the Libriscan Administration system, so that users can access one or more organizations and/or assist in the /admin section.

### 4.1 Role Types and Permissions
- **Admin:** Full control over collections, users, and configurations (e.g., edit documents, manage roles).
- **Editor:** Upload, review, and edit documents within assigned libraries.
- **Guest:** View-only access to collections.
- **Reviewer:** Focused on QA tasks, such as correcting text and metadata.
Roles are scoped to libraries or consortiums (e.g., Merrimack Valley Library Consortium).

### 4.2 How to Create a New User Account

Access the admin portal at `/admin`. Navigate to "User Roles" and assign roles to users. A user can have multiple roles across entities.

1. From the Libriscan Admin dashboard, locate the BIBLIOS section in the left sidebar
2. Find Users in the list (it will be highlighted in yellow when selected)
3. Click the + Add button next to Users

#### Fill in User Details

On the "Add user" form, complete the following fields:

#### Basic Information:

* First name: Enter the user's first name
* Last name: Enter the user's last name
* Email address: Enter the user's email address (this will be their login)

#### Password Requirements:

* Password: Enter a password that meets the following criteria:
* Cannot be too similar to personal information
* Must contain at least 8 characters
* Cannot be a commonly used password
* Cannot be entirely numeric
* Password confirmation: Re-enter the same password for verification

#### User Status:

* Staff status: Check this box if the user should be able to log into the admin site. This will allow the user to create new users and manage other types of data.
* Active: Check this box to designate the user as active (uncheck to disable the account instead of deleting)

#### Groups (Optional):

If the new user is part of the admin staff, it must have the “Libriscan Admin Staff” group assigned as well.
* Select the Libriscan Admin Staff group from the "Available groups" list
* Click the arrow button to move it to "Chosen groups"

#### Save the User

Once all required information is entered, click one of the save options at the bottom:

* SAVE: Saves the user and returns to the user list
* Save and add another: Saves the user and opens a new blank form
* Save and continue editing: Saves the user and keeps the current form open for further editing

###: 4.3 Add a User Role

After creating the user account, you need to assign them a role within an organization.

1. From the left sidebar, locate User roles under the BIBLIOS section
2. Click the + Add button next to User roles. _Alternatively, you can click on "User roles" to view the list and then click the ADD USER ROLE button in the top right corner._

#### Configure the User Role

On the "Add user role" form

1. User: Select the user account from the dropdown menu (e.g., user@domain.com)
1. Organization: Select the organization the user will be associated with (e.g., Amesbury Public Library)
1. Role: Select the appropriate role from the dropdown (e.g., Archivist, Editor)

#### Save the User Role

Click one of the save options:

* SAVE: Saves the user role and returns to the user roles list
* Save and add another: Saves and opens a new form to add another user role
* Save and continue editing: Saves and keeps the current form open

#### Additional Notes
* Multiple Roles: A single user can have multiple roles across different organizations. Simply repeat Step 3 to add additional user roles.
* Editing Users: To modify an existing user's information, go to the Users list and click the user's email address.
* Editing User Roles: To modify existing user roles, go to the User Roles list and click on the role you want to change.
* Remove All Groups/Permissions: Use the "Remove all groups" or "Remove all user permissions" options to quickly clear selections.

#### Summary
The complete workflow for adding a new user is:
1. Login to /admin with admin credentials
2. Create User Account: Navigate to Users > Add > Fill in details > Save
3. Assign User Role: Navigate to User roles > Add > Select user, organization, and role > Save
The user will now be able to log in with their email address and password and access resources based on their assigned role and organization.

## 5. User Interface Overview

### 5.1 Admin Portal
Located at `/admin` (e.g., `http://127.0.0.1:8000/admin`). Use for managing users, roles, collections, and data.

### 5.2 Main Dashboard
After login, view collections, series, and documents. Browse hierarchical structures (e.g., collections > series > documents).

### 5.3 Navigation and Styling
The interface uses Tailwind CSS and daisyUI for responsive, modern components (e.g., cards, buttons). Example: Documents display in card format with images and actions.

## 6. Workflow Guide

### 6.1 Document Upload
Upload scanned images (TIFF, JPG, PNG) to a secure folder. The system groups images by file names and suggests page order; manually adjust as needed.

### 6.2 Image Preprocessing
Automatic enhancements: Adjust contrast, align pages, remove noise. Triggered after upload.

### 6.3 Text Recognition and Confidence Scoring
Uses AWS Textract for OCR/HTR. Each word gets a confidence score (e.g., 96.24% for "all").

### 6.4 Quality Review (QA)
View original image alongside extracted text. Flagged words:
- Red: Low confidence.
- Orange: Moderate.
- Yellow: High.
Click suggestions for corrections or edit manually.

### 6.5 Document Assembly
Reassemble reviewed pages into PDF, plain text, and metadata files (JSON/CSV).

### 6.6 Metadata Extraction
Automatic extraction of key fields (e.g., dates, names, addresses) using AWS Comprehend or rules-based NER.

### 6.7 Publishing to Digital Systems
Upload verified records to Omeka or other DAM systems. Patrons can then search via the library catalog.

## 7. Advanced Features

### 7.1 Error Flagging and Confidence Indicators
Focus review on low-confidence segments. System provides accuracy percentage per document.

### 7.2 Metadata Management
Edit extracted metadata in the review interface. Standardize fields for catalog integration.

### 7.3 Integration with External Systems (e.g., Omeka)
Automated upload process; minimize manual entry.

## 8. Troubleshooting and Support

### 8.1 Common Issues
- Upload failures: Check file formats and sizes.
- Low OCR accuracy: Use historical language models; review manually.

### 8.2 Error Messages and Resolutions
- "Confidence too low": Flag for review.
- Database errors: Run migrations again.

### 8.3 Contacting Support
Report issues via GitHub repository. For APL, contact MVLC IT or Crimson Vision.

## 9. Security and Best Practices

### 9.1 Data Privacy and Encryption
All traffic uses HTTPS. API keys encrypted in database. Use RBAC to limit access.

### 9.2 Backup and Maintenance
Back up SQLite file regularly. Update dependencies via `pip`.

## 10. Appendices

### 10.1 Glossary
- **OCR:** Optical Character Recognition.
- **HTR:** Handwritten Text Recognition.
- **DAM:** Digital Asset Management.

### 10.2 External Dependencies
- AWS Textract: Text extraction.
- Django: Web framework.
- See full list in proposal appendices.

### 10.3 Sample Workflow Example
For a deed document (e.g., William Osgood to Jacob Rowell, 1804): Upload images, review low-confidence words (e.g., correct "ROW" to "KNOW"), extract metadata, export PDF.