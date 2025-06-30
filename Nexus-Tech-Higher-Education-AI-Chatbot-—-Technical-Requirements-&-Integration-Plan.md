## Overview

Nexus Tech offers a multi-phase AI chatbot solution tailored for universities, supporting both public engagement and internal use by students and staff. This document outlines the technical requirements, integration steps, and available options for each phase.

---

## Phase 1: Public AI Chatbot (Lead Generation & Prospective Student Support)

**Target Users:** Website visitors (no login)

### Key Features

* AI chatbot embedded directly into the university website
* Assists prospective students and collects lead information

### Technical Workflow

1. University provides the primary website URL
2. Nexus Tech's crawler scrapes all public-facing pages (respects `robots.txt`)
3. Extracted content is vectorized into a searchable knowledge base
4. Admin dashboard allows university staff to select/exclude specific pages
5. University embeds the chatbot using a simple 1-line script or iframe

### Requirements

* Access to public university website (main domain)
* No authentication required
* Optional: Access to Google Tag Manager or CMS for embedding

### Security & Hosting

* Secure cloud hosting (self-hosting available if preferred)
* GDPR and ISO-compliant data processing

---

## Phase 2: Internal Support Chatbot (Current Students & Staff)

**Target Users:** Authenticated users (student/staff portals)

### Key Features

* Personalized support tailored to student/staff profiles
* Answers academic FAQs, sends reminders, and tracks deadlines

### Integration Options

1. **API-Based Integration (Preferred)**

   * IT team provides APIs to share non-sensitive data:

     * User role (student/staff), program, academic year/semester
     * Enrolled courses, academic calendar
     * Support/helpdesk contact info
   * Our chatbot queries the API in real-time for personalization

2. **CSV Upload or Database Sync (Alternative)**

   * Daily or weekly upload of CSVs with non-sensitive data
   * Lower interactivity, suitable when APIs are unavailable

3. **Custom API Development**

   * Nexus Tech engineers collaborate with the university's IT team to develop APIs
   * Full documentation and handoff included

### Security & Compliance

* No sensitive data collected (e.g., grades, credentials, financials)
* All data handling follows strict privacy and compliance protocols
* Self-hosting option available for institutions with internal policies

---

## Phase 3: AI Academic Assistant within LMS (e.g., Moodle, Canvas)

**Target Users:** Students and course coordinators

### Key Features

* Chatbot embedded directly in LMS course pages
* Supports study assistance, Q\&A, material clarification

### Integration Requirements

* Teaching staff upload content (PDFs, tutorials, lecture notes)
* Role-based access control to enable/disable chatbot (e.g., during exams)
* Content ingestion via API or manual upload portal

### Ethical & Academic Integrity Considerations

* Collaborate with IT and academic staff to restrict usage during assessments
* Monitor activity for responsible and compliant use

---

## Contact

**Nexus Tech Engineering Team**
Email: [[dev@nexustechglobal.com](mailto:dev@nexustechglobal.com)](mailto:dev@nexustechglobal.com)