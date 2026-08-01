# Database Design

## Overview

Sentinel AI uses a relational database to store users, uploaded media, analysis results, reports, and application data. The schema is designed to be modular, scalable, and extensible as new forensic capabilities are added.

**Primary Database:** PostgreSQL

---

# Database Goals

* Maintain data integrity
* Support image and video analysis
* Track analysis history
* Store forensic reports
* Support future enterprise features
* Enable efficient querying and reporting

---

# Core Entities

## Users

Stores registered user information.

**Fields**

* id
* full_name
* email
* password_hash
* role
* profile_image
* is_verified
* created_at
* updated_at

---

## Media

Stores uploaded images and videos.

**Fields**

* id
* user_id
* file_name
* original_file_name
* file_type (image/video)
* file_size
* mime_type
* storage_path
* file_hash
* uploaded_at

---

## Analysis

Represents a forensic analysis request.

**Fields**

* id
* media_id
* user_id
* status
* authenticity_score
* ai_generated_score
* manipulation_score
* started_at
* completed_at

---

## Analysis Modules

Stores the output of each forensic module.

Examples:

* Metadata
* ELA
* Noise Analysis
* OCR
* Object Detection
* Face Detection
* Deepfake Detection

**Fields**

* id
* analysis_id
* module_name
* status
* confidence_score
* execution_time
* result

---

## Reports

Stores generated forensic reports.

**Fields**

* id
* analysis_id
* report_type
* report_path
* generated_at

---

## API Keys *(Future)*

Stores API credentials for developers and enterprise users.

**Fields**

* id
* user_id
* api_key
* status
* created_at
* expires_at

---

## Audit Logs

Stores important system activities.

Examples:

* Login
* Upload
* Analysis
* Report Download
* API Access

**Fields**

* id
* user_id
* action
* resource
* ip_address
* created_at

---

# Entity Relationships

```text id="gq4zwd"
Users
   │
   ├──────────────┐
   │              │
   ▼              ▼
Media         Audit Logs
   │
   ▼
Analysis
   │
   ├──────────────┐
   │              │
   ▼              ▼
Analysis     Reports
Modules
```

---

# Suggested Tables

| Table            | Purpose                                   |
| ---------------- | ----------------------------------------- |
| users            | User accounts                             |
| media            | Uploaded images and videos                |
| analyses         | Analysis requests                         |
| analysis_modules | Results from individual forensic modules  |
| reports          | Generated reports                         |
| audit_logs       | System activity logs                      |
| api_keys         | Public & enterprise API access *(Future)* |

---

# Data Flow

```text id="c91wta"
User
   │
   ▼
Upload Media
   │
   ▼
Media Table
   │
   ▼
Create Analysis
   │
   ▼
Run AI Modules
   │
   ▼
Store Module Results
   │
   ▼
Generate Report
```

---

# Indexing Strategy

Create indexes on frequently queried fields.

Recommended indexes:

* email
* user_id
* media_id
* analysis_id
* status
* uploaded_at
* created_at
* file_hash

---

# Data Retention

Media and analysis data should support configurable retention policies.

Examples:

* Delete uploaded files after a configurable period (optional)
* Retain reports until manually deleted
* Preserve audit logs for security and compliance
* Support user-requested data deletion

---

# Security Considerations

* Store hashed passwords only
* Encrypt sensitive information
* Validate uploaded files
* Store file paths instead of binary data
* Use UUIDs for public identifiers
* Enforce role-based access control (RBAC)

---

# Future Enhancements

As Sentinel AI evolves, additional tables may include:

* teams
* workspaces
* investigations
* evidence
* comments
* notifications
* model_versions
* datasets
* subscriptions
* billing
* webhooks
* user_preferences

---

# Database Design Principles

* Normalize data where practical
* Use foreign keys to maintain relationships
* Prefer UUIDs over auto-increment IDs
* Store structured metadata using JSONB where appropriate
* Keep AI module results modular and extensible
* Design for scalability without premature optimization
