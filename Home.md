# LibriScan User Manual (Draft)

## Introduction

### Overview
LibriScan is a historical document text extraction system designed for organizations like the Amesbury Public Library (APL) to digitize and transcribe scanned documents, such as historical house deeds. It automates optical character recognition (OCR) and handwritten text recognition (HTR) while providing tools for human review to ensure accuracy. The system integrates with existing digital asset management platforms, enabling full-text search and metadata querying for improved accessibility and preservation.

This manual provides step-by-step guidance for installing, configuring, and using LibriScan. It is based on the system's architecture, which includes Django for the backend, Tailwind CSS and daisyUI for styling, and integrations with services like AWS Textract for text extraction.

### Objectives and Benefits
- **Primary Objectives:** Automate transcription of printed and handwritten text, extract metadata (e.g., dates, names, addresses), and integrate with library catalogs for searchable access.
- **Benefits:** Reduces manual handling of fragile documents, saves staff time (targeting an 80% reduction in processing time), improves accuracy through confidence scoring, and enhances public access to historical records.

### Intended Audience
This manual is for:
- Library staff (e.g., librarians, reviewers) performing day-to-day tasks like uploading and reviewing documents.
- Administrators and IT personnel handling setup, user management, and maintenance.
- End-users (e.g., patrons) searching digitized collections (limited to read-only access via integrated systems).

## System Requirements

### Hardware and Software Prerequisites
- **Operating System:** macOS, Linux, or Windows.
- **Python:** Version 3.14 or higher.
- **Database:** SQLite (default for small setups) or PostgreSQL/MySQL for larger deployments.
- **Browser:** Modern web browser (e.g., Chrome, Firefox) for the interface.
- **Dependencies:** Listed in `requirements.txt` (e.g., Django, Gunicorn).
- **Optional:** Docker for containerized deployment; AWS account for Textract/Comprehend integration.

### Hosting and Deployment
LibriScan is designed for cloud hosting (e.g., AWS EC2, LightSail, or Fargate) but can run locally. Estimated AWS costs: $10–$20/month for low-usage setups.

## Developer Setup

### Cloning the Repository
Checkout the `stage` branch:
```
git checkout stage
cd libriscan
```

### Creating and Activating a Virtual Environment
Using venv (recommended):
```
python -m venv venv
source venv/bin/activate  # macOS/Linux
.\venv\Scripts\activate   # Windows
```
Or using conda:
```
conda create -n libriscan python=3.14
conda activate libriscan
```

### Installing Dependencies
```
pip install -r requirements.txt
```

### Database Migrations and Initial Data Loading
```
python manage.py migrate
python manage.py loaddata orgs
python manage.py loaddata collections
python manage.py loaddata docs
python manage.py loaddata memberships
python manage.py loaddata series
# Load data for all other fixtures in biblios/fixtures
```

### Creating a Superuser
```
python manage.py createsuperuser
```

### Running the Development Server
```
python manage.py runserver
```
Access at `http://127.0.0.1:8000`.


## User Interface Overview

### Admin Portal
Located at `/admin` (e.g., `http://127.0.0.1:8000/admin`). Use for managing users, roles, collections, and data.

### Main Dashboard
After login, view collections, series, and documents. Browse hierarchical structures (e.g., collections > series > documents).

### Navigation and Styling
The interface uses Tailwind CSS and daisyUI for responsive, modern components (e.g., cards, buttons). Example: Documents display in card format with images and actions.

## Workflow Guide

### Document Upload
Upload scanned images (TIFF, JPG, PNG) to a secure folder. The system groups images by file names and suggests page order; manually adjust as needed.

### Image Preprocessing
Automatic enhancements: Adjust contrast, align pages, remove noise. Triggered after upload.

### Text Recognition and Confidence Scoring
Uses AWS Textract for OCR/HTR. Each word gets a confidence score (e.g., 96.24% for "all").

### Quality Review (QA)
View original image alongside extracted text. Flagged words:
- Red: Low confidence.
- Orange: Moderate.
- Yellow: High.
Click suggestions for corrections or edit manually.

### Document Assembly
Reassemble reviewed pages into PDF, plain text, and metadata files (JSON/CSV).

### Metadata Extraction
Automatic extraction of key fields (e.g., dates, names, addresses) using AWS Comprehend or rules-based NER.

### Publishing to Digital Systems
Upload verified records to Omeka or other DAM systems. Patrons can then search via the library catalog.

## Troubleshooting and Support

### Common Issues
- Upload failures: Check file formats and sizes.
- Low OCR accuracy: Use historical language models; review manually.

### Error Messages and Resolutions
- "Confidence too low": Flag for review.
- Database errors: Run migrations again.

### Contacting Support
Report bugs via GitHub repository. 

## Security and Best Practices

### Data Privacy and Encryption
All traffic uses HTTPS. Use RBAC to limit access.

### Backup and Maintenance
Back up SQLite file regularly. Update dependencies via `pip`.

## Appendices

### Glossary
- **OCR:** Optical Character Recognition.
- **HTR:** Handwritten Text Recognition.
- **DAM:** Digital Asset Management.

### External Dependencies
- AWS Textract: Text extraction.
- Django: Web framework.
- See full list in proposal appendices.

### Sample Workflow Example
For a deed document (e.g., William Osgood to Jacob Rowell, 1804): Upload images, review low-confidence words (e.g., correct "ROW" to "KNOW"), extract metadata, export PDF.