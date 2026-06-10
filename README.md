# Brixa — AI-Assisted Document Management SaaS for Construction Companies

<p align="center">
  <strong>AI-assisted document management for construction companies.</strong><br>
  OCR · Hybrid ML pipeline · Business rules · Human validation · SaaS architecture · Stripe subscription flow
</p>

<p align="center">
  <img alt="Source code status" src="https://img.shields.io/badge/source%20code-private-red">
  <img alt="Project status" src="https://img.shields.io/badge/status-V1%20production--ready-blue">
  <img alt="Built with Python" src="https://img.shields.io/badge/Python-FastAPI-green">
  <img alt="AI ML" src="https://img.shields.io/badge/AI%20%2F%20ML-Hybrid%20Document%20Intelligence-purple">
  <img alt="SaaS" src="https://img.shields.io/badge/SaaS-Stripe%20%2B%20Auth%20%2B%20PostgreSQL-orange">
</p>

> **Private-source project.**  
> This repository is a public showcase. The production source code, business logic, classification rules, model pipeline, infrastructure secrets and sensitive implementation details are not public.

---

## Live Product

**Website:** https://brixa.fr

Brixa is a real SaaS product built for construction companies that need to classify, read, validate and organize administrative documents.

---

## Overview

**Brixa** is a B2B SaaS platform designed to help construction companies manage administrative documents more efficiently.

Construction companies handle many document types every day:

- supplier invoices;
- client invoices;
- quotes;
- purchase orders;
- delivery notes;
- worksite reports;
- service orders;
- certificates and insurance documents;
- payment proposals;
- scanned documents and mobile photos.

Brixa turns that fragmented process into a structured document workflow:

```text
Upload
  ↓
OCR / text extraction
  ↓
Document classification
  ↓
Business field extraction
  ↓
Automatic routing
  ↓
Human validation when needed
  ↓
Organized document library
```

The goal is not only to classify files, but to create a usable business workflow for real construction companies.

---

## Why Brixa Exists

Administrative work in construction companies creates real friction:

- documents are difficult to find;
- scanned files are not searchable;
- supplier documents are mixed with client documents;
- certificates and insurance documents are hard to track;
- accounting teams often ask for missing documents;
- manual classification is slow and error-prone;
- worksite documents are spread across several folders or tools.

Brixa was built to reduce that friction by combining OCR, applied AI, business-specific classification logic and human validation.

---

## What I Built

I designed and developed the technical side of Brixa end to end:

- Python / FastAPI backend;
- REST API structure;
- authentication and user sessions;
- company workspaces;
- secure multi-file upload;
- company-isolated file storage;
- real PDF preview;
- OCR pipeline for native PDFs, scanned PDFs and images;
- document classification workflow;
- hybrid rule-based + ML-oriented document pipeline;
- business field extraction;
- entity normalization;
- human validation workflow;
- document library;
- responsive desktop/mobile interface;
- protected routes;
- admin dashboard;
- blog/admin content system;
- email confirmation flow;
- Stripe Checkout integration;
- Stripe webhook flow;
- trial and subscription access logic;
- Render deployment and production configuration;
- robots.txt / sitemap.xml / Search Console setup;
- manual QA and field-test iteration with a construction-domain expert.

Brixa is part of my path as a **Python developer oriented toward AI / Machine Learning**, with the goal of evolving into a **Machine Learning Engineer** profile through real end-to-end projects.

---

## My Role

I built Brixa as a full product, not just as a single feature or a notebook.

Objectively, the project required work that usually belongs to several different roles:

| Area | What I handled |
|---|---|
| Backend Python Developer | FastAPI, REST APIs, PostgreSQL, SQLAlchemy, authentication, Stripe, deployment |
| AI / ML-Oriented Developer | OCR, document classification, extraction pipeline, business validation, hybrid rules + ML logic |
| Full Stack Developer | Frontend interface, responsive mobile UX, frontend/backend integration |
| Product Builder | V1/V2 prioritization, roadmap, feature trade-offs, product positioning |
| UX / Workflow Designer | “To review” screen, validation flow, document organization, user journey |
| SaaS Builder | Free trial, subscription model, Stripe Checkout, landing page, production setup |
| QA / Test-Oriented Builder | Manual tests, bug fixes, expert feedback, real document validation |
| Technical Project Lead | Technical decisions, priority organization, coordination with a construction-domain expert |

Summary:

> I designed and developed Brixa end to end: Python/FastAPI backend architecture, document AI pipeline, OCR, business workflow, SaaS deployment, Stripe integration, field testing and iteration with a construction-domain expert.

This is what makes the project meaningful: it is not only a coded feature or a standalone ML model. It is a complete SaaS product that combines several technical and product responsibilities.

---

## Screenshots

> Screenshots should be added before publishing the public repository.  
> No real customer data, private emails, internal tokens or sensitive documents should appear in screenshots.

Recommended structure:

```text
assets/
  screenshots/
    01-landing-page.png
    02-upload-dashboard.png
    03-review-screen.png
    04-documents-library.png
    05-mobile-view.png
    06-admin-or-settings.png
  architecture/
    architecture-diagram.png
  demo/
    brixa-demo.mp4
```

### 1. Landing Page

![Landing Page](./assets/screenshots/01-landing-page.png)

### 2. Upload Dashboard

![Upload Dashboard](./assets/screenshots/02-upload-dashboard.png)

### 3. Human Review Screen

![Review Screen](./assets/screenshots/03-review-screen.png)

### 4. Document Library

![Documents Library](./assets/screenshots/04-documents-library.png)

### 5. Mobile View

![Mobile View](./assets/screenshots/05-mobile-view.png)

### 6. Admin / Settings

![Admin or Settings](./assets/screenshots/06-admin-or-settings.png)

---

## Hybrid AI / ML Approach

Brixa uses a **hybrid document intelligence approach**:

```text
OCR
  + ML-oriented classification pipeline
  + business rules
  + entity normalization
  + confidence-based routing
  + human validation
```

This hybrid approach matters because real business documents are messy.

A pure ML model is not enough: real documents contain inconsistent layouts, incomplete fields, scanned images, OCR noise and business-specific exceptions.

A pure rule-based system is too rigid: it cannot adapt well to document variety.

Brixa combines both approaches:

- **OCR** extracts raw text from PDFs, scans and images;
- **ML-oriented classification** predicts document types;
- **business rules** apply construction-specific logic;
- **entity normalization** merges similar company names;
- **confidence routing** decides what can be classified automatically and what needs review;
- **human validation** keeps the workflow reliable.

---

## Technical Architecture

```text
frontend/
  index.html
  landing.html
  login.html
  signup.html
  verify-email.html
  admin.html
  contact.html
  legal/

src/
  api.py
  auth/
  upload/
  ocr/
  storage/
  admin/
  document_pipeline.py
  extraction.py
  business_rules.py
  entity_normalization.py
  stripe_routes.py
```

### Backend

- Python
- FastAPI
- SQLAlchemy
- PostgreSQL
- JWT authentication
- HTTP-only cookies
- protected API routes
- company-level access isolation
- Stripe Checkout and webhook handling

### Frontend

- HTML
- CSS
- JavaScript
- responsive SaaS dashboard
- upload workflow
- review workflow
- document library
- settings page
- landing page
- legal pages
- contact page
- admin dashboard

### OCR / Document Processing

- PyMuPDF for native PDF text extraction
- Tesseract / pytesseract for scanned PDFs and images
- Pillow for image preprocessing
- OCR status handling
- fallback states when OCR fails
- document field extraction
- entity normalization

### SaaS / Production

- Render deployment
- environment variables
- production secrets outside the codebase
- CORS configuration
- secure file access
- Stripe Checkout
- Stripe webhook endpoint
- trial / subscription access logic
- Google Search Console, robots.txt and sitemap.xml

---

## Architecture Diagram

```mermaid
flowchart TD
    A[User uploads document] --> B[Secure upload API]
    B --> C[Company-isolated file storage]
    B --> D[Document database record]
    D --> E[OCR / Text Extraction]
    E --> F[Document Pipeline]
    F --> G[Hybrid Classification]
    G --> H[Business Rules]
    H --> I{Confidence / Risk}
    I -->|High confidence| J[Ready to classify]
    I -->|Needs review| K[Human validation screen]
    J --> L[Validated document library]
    K --> L
    L --> M[Search / Filters / Grouped views]
    N[Stripe / Subscription access] --> A
```

If Mermaid is not enabled, replace this section with:

```text
assets/architecture/architecture-diagram.png
```

---

## Product Workflow

1. The user uploads documents.
2. Brixa extracts text using OCR or native PDF text extraction.
3. The system predicts the document type.
4. Business rules and extraction logic identify useful fields.
5. The document is either ready to classify or sent to human review.
6. The user validates or corrects important fields.
7. The document becomes searchable and organized by client, supplier, worksite or certificate.

The product is designed around a simple principle:

> Automate what is reliable, but keep human validation when the document is sensitive or uncertain.

---

## Security and SaaS Foundations

Brixa includes several production-oriented foundations:

- user authentication;
- HTTP-only session cookie;
- company workspaces;
- document isolation by company;
- protected upload routes;
- protected file preview routes;
- upload size limits;
- allowed file extensions;
- environment-based secrets;
- private source code repository;
- Stripe variables stored outside the codebase;
- admin access control;
- email confirmation;
- deployment configuration separated from business logic.

No API keys, database URLs, Stripe secrets or production credentials are included in this public repository.

---

## Current Status

Brixa is currently in a **V1 production-ready / pre-commercial validation stage**.

Implemented foundations:

- SaaS landing page;
- authentication;
- email confirmation;
- company workspace;
- document upload;
- secure file storage;
- real PDF preview;
- OCR for images and scanned documents;
- document classification pipeline;
- review workflow;
- document validation;
- document library;
- entity normalization;
- delete document feature;
- admin dashboard;
- blog/admin content system;
- legal pages;
- contact page;
- Stripe Checkout test validation;
- Stripe webhook flow;
- live payment readiness;
- robots.txt and sitemap.xml.

Remaining before broader commercial launch:

- final live Stripe environment check;
- final end-to-end production acceptance test;
- public demo assets;
- commercial outreach and field feedback.

---

## Roadmap

### V1 — Document Intelligence Foundation

- Upload documents
- OCR and text extraction
- Document classification
- Human validation
- Document library
- Company workspace
- Subscription access

### V1.1 — Invoicing and Quotes Module

- Quote generation
- Invoice generation
- Client records
- Supplier records
- Document-to-invoice workflow
- Payment tracking

### V2 — Advanced AI Assistant

- Search across documents
- Document Q&A
- Business alerts
- Certificate expiration detection
- Smarter document routing
- RAG-based assistant for construction administration

---

## What I Learned

Building Brixa helped me work on problems that go beyond a tutorial project:

- designing a SaaS product around a real business workflow;
- connecting AI / ML-oriented logic to a usable interface;
- building a document pipeline instead of a standalone model;
- dealing with OCR noise and imperfect real-world data;
- combining business rules with machine learning-oriented classification;
- implementing human validation for reliability;
- structuring backend modules;
- protecting user and company data;
- thinking about deployment, subscriptions, security and product readiness;
- iterating from field feedback with a domain expert.

The biggest lesson:

> AI becomes valuable when it is integrated into a workflow that real users can understand, correct and trust.

---

## Recruiter / Technical Review Notes

This project is relevant for roles involving:

- Python development;
- backend development;
- applied AI;
- machine learning engineering;
- document automation;
- SaaS backend development;
- product-oriented engineering;
- startup engineering;
- data / ML product development.

What this project demonstrates:

- ability to build beyond notebooks;
- ability to connect backend, frontend and AI logic;
- understanding of production constraints;
- product thinking;
- ability to work with real business problems;
- ability to iterate based on expert feedback;
- ability to build a complete technical foundation for a SaaS product;
- ability to handle ambiguity and ship progressively.

The full source code is private, but the architecture, product logic, screenshots and demo can be reviewed publicly.

---

## Business / Investor Notes

Brixa targets a clear operational problem in the construction industry: administrative document management.

The product is positioned around:

- time saved on document classification;
- better access to invoices, certificates, quotes and worksite documents;
- reduced document loss;
- improved accounting preparation;
- structured workflows for small and medium construction companies;
- future expansion into invoicing, quotes, alerts and document Q&A.

This public repository is not the product itself. It is a transparent technical and product overview designed to show the seriousness of the build while keeping the implementation private.

---

## Related Machine Learning Background

My learning path is focused on Python, Machine Learning, Deep Learning and applied AI.

Certifications include:

- Machine Learning Specialization — DeepLearning.AI / Stanford Online, completed through Coursera;
- Supervised Machine Learning: Regression and Classification — DeepLearning.AI / Stanford Online;
- Advanced Learning Algorithms — DeepLearning.AI / Stanford Online;
- Unsupervised Learning, Recommenders, Reinforcement Learning — DeepLearning.AI / Stanford Online;
- Applied Machine Learning in Python — University of Michigan;
- Structuring Machine Learning Projects — DeepLearning.AI;
- AI For Everyone — DeepLearning.AI;
- Scientific Computing with Python — freeCodeCamp;
- Responsive Web Design — freeCodeCamp.

This background supports the technical direction of Brixa: applied AI, document automation, ML-oriented classification and production-oriented software engineering.

---

## Other Projects

### End-to-End Income Classification ML Pipeline

A separate machine learning project focused on:

- classification pipeline;
- imbalanced dataset handling;
- preprocessing;
- feature engineering;
- model comparison;
- XGBoost;
- recall-oriented strategy;
- ROC AUC / PR AUC evaluation;
- FastAPI prediction endpoint;
- Streamlit interface.

Reported results:

```text
ROC AUC: 0.93
PR AUC: 0.83
Accuracy: 0.84
```

This project supports the ML side of my profile by showing a more classical supervised learning pipeline with metrics, model comparison and API/interface packaging.

### Nasdaq Quant ML Strategy Project

A separate research project focused on:

- financial time series;
- feature engineering;
- temporal train / validation / test split;
- machine learning classification;
- backtesting;
- risk and robustness analysis.

This project is still evolving. The goal is not to present a toy trading notebook, but to progressively build a more realistic ML research and backtesting workflow.

### Early ML Projects

Smaller early projects include:

- ML Pipeline for Breast Cancer Diagnosis;
- ML Pipeline for Fruit Classification.

These are simpler learning projects and are not positioned as main portfolio projects, but they show progression before larger applied projects.

---

## Why This Project Matters

Brixa demonstrates more than basic coding ability.

It combines:

- real business problem analysis;
- applied AI / ML thinking;
- backend engineering;
- frontend development;
- document processing;
- OCR;
- security;
- SaaS architecture;
- product design;
- deployment;
- Stripe subscription flow;
- user feedback and iteration.

The goal is to build useful AI products that solve real operational problems.

---

## Public Repository Structure

Recommended public repository structure:

```text
brixa-public-showcase/
  README.md
  NOTICE.md
  assets/
    screenshots/
      01-landing-page.png
      02-upload-dashboard.png
      03-review-screen.png
      04-documents-library.png
      05-mobile-view.png
      06-admin-or-settings.png
    architecture/
      architecture-diagram.png
    demo/
      brixa-demo.mp4
```

This public repository should not contain:

- production source code;
- API keys;
- Stripe keys;
- database URLs;
- Render secrets;
- internal business rules;
- private customer data;
- real uploaded documents;
- sensitive implementation details.

---

## Repository Notice

This repository does **not** contain the full source code.

The production code, business logic, classification rules, model pipeline and sensitive implementation details remain private.

This public repository is intended for:

- project presentation;
- portfolio use;
- recruiter review;
- product communication;
- technical overview.

---

## Author

**Rémy MEYER**  
Founder and lead developer of the Brixa technical project.

Python developer oriented toward AI / Machine Learning, building end-to-end applied ML and SaaS products.

---

## License

Proprietary — All rights reserved.

The source code, interface, business logic, classification rules, document processing pipeline and SaaS architecture are not open source.
