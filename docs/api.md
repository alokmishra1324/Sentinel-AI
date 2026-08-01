# API Documentation

## Overview

Sentinel AI exposes REST APIs that allow the frontend and external clients to interact with the platform. All APIs return JSON responses and follow a consistent request and response structure.

Base URL

/api/v1


---

# Authentication

All protected endpoints require a valid JWT access token.

```
Authorization: Bearer <access_token>
```

---

# Authentication APIs

## Register

```
POST /auth/register
```

Create a new user account.

---

## Login

```
POST /auth/login
```

Authenticate a user and return access tokens.

---

## Logout

```
POST /auth/logout
```

Invalidate the current session.

---

## Refresh Token

```
POST /auth/refresh
```

Generate a new access token.

---

## Get Profile

```
GET /users/me
```

Return the authenticated user's profile.

---

# Image APIs

## Upload Image

```
POST /images/upload
```

Upload an image for forensic analysis.

---

## Get Image

```
GET /images/{imageId}
```

Retrieve uploaded image information.

---

## Delete Image

```
DELETE /images/{imageId}
```

Remove an uploaded image.

---

# Video APIs

## Upload Video

```
POST /videos/upload
```

Upload a video for forensic analysis.

---

## Get Video

```
GET /videos/{videoId}
```

Retrieve uploaded video information.

---

## Delete Video

```
DELETE /videos/{videoId}
```

Delete uploaded video.

---

# Analysis APIs

## Start Analysis

```
POST /analysis/start
```

Start image or video analysis.

---

## Get Analysis Status

```
GET /analysis/{analysisId}/status
```

Return the current processing status.

Possible states:

* Queued
* Processing
* Completed
* Failed

---

## Get Analysis Result

```
GET /analysis/{analysisId}
```

Return the complete forensic analysis.

---

## Cancel Analysis

```
POST /analysis/{analysisId}/cancel
```

Cancel a running analysis.

---

## Delete Analysis

```
DELETE /analysis/{analysisId}
```

Delete analysis history.

---

# Report APIs

## Generate Report

```
POST /reports/{analysisId}
```

Generate a forensic report.

---

## Get Report

```
GET /reports/{reportId}
```

Retrieve report details.

---

## Download Report

```
GET /reports/{reportId}/download
```

Download the report in PDF format.

---

## Delete Report

```
DELETE /reports/{reportId}
```

Delete a report.

---

# Dashboard APIs

## Dashboard Summary

```
GET /dashboard/summary
```

Return dashboard statistics.

Examples:

* Total analyses
* Images analyzed
* Videos analyzed
* Reports generated

---

## Recent Activity

```
GET /dashboard/recent
```

Return recent analyses and reports.

---

# Search APIs

## Search Analyses

```
GET /search
```

Search analyses using keywords and filters.

Filters may include:

* File type
* Date
* Status
* User
* Authenticity score

---

# Health APIs

## Health Check

```
GET /health
```

Returns application health status.

---

## API Version

```
GET /version
```

Returns the current API version.

---

# Response Format

## Success Response


{
  "success": true,
  "message": "Request completed successfully.",
  "data": {}
}


---

## Error Response

```json
{
  "success": false,
  "message": "An error occurred.",
  "errors": []
}
```

---

# HTTP Status Codes

| Code | Description             |
| ---- | ----------------------- |
| 200  | Success                 |
| 201  | Resource Created        |
| 202  | Accepted for Processing |
| 204  | No Content              |
| 400  | Bad Request             |
| 401  | Unauthorized            |
| 403  | Forbidden               |
| 404  | Resource Not Found      |
| 409  | Conflict                |
| 422  | Validation Error        |
| 429  | Too Many Requests       |
| 500  | Internal Server Error   |

---

# API Versioning

* Current Version: `v1`
* Base Path: `/api/v1`
* Future versions will be introduced without breaking existing APIs.

---

# Future APIs

The following endpoints are planned for future releases:

### AI Assistant

* `/assistant/chat`

### Reverse Image Search

* `/search/image`

### Reverse Video Search

* `/search/video`

### Browser Extension

* `/verify/url`

### Enterprise APIs

* `/enterprise/*`

### Public Verification API

* `/verify`

### Webhooks

* `/webhooks`

---

# API Design Principles

* RESTful architecture
* Stateless requests
* Consistent response format
* JWT-based authentication
* Versioned endpoints
* Clear error messages
* Secure file uploads
* Comprehensive API documentation
