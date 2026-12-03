# CRM API Server

A local mock CRM API server that provides account, contact, opportunity, content, and enrichment data for building your salesroom application. Run the binary — no signups, API keys, or external dependencies required.

## Quick Start

```bash
# macOS (Apple Silicon)
chmod +x ./crm-server-darwin-arm64
./crm-server-darwin-arm64

# macOS (Intel)
chmod +x ./crm-server-darwin-amd64
./crm-server-darwin-amd64

# Linux (x86_64)
chmod +x ./crm-server-linux-amd64
./crm-server-linux-amd64

# Linux (ARM)
chmod +x ./crm-server-linux-arm64
./crm-server-linux-arm64

# Windows
crm-server-windows-amd64.exe
```

The server starts on **http://localhost:8080** by default. Override with the `PORT` environment variable:

```bash
PORT=3001 ./crm-server-darwin-arm64
```

---

## Authentication

All endpoints (except login and static content) require a JWT token. Obtain one by logging in, then pass it as a Bearer token.

### Login

```
POST /api/auth/login
Content-Type: application/json

{
  "email": "sarah.chen@salesroom.io",
  "password": "demo1234"
}
```

**Response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user": {
    "id": "user_001",
    "email": "sarah.chen@salesroom.io",
    "name": "Sarah Chen",
    "role": "rep"
  }
}
```

### Available Users

| Email | Role | Description |
|---|---|---|
| `sarah.chen@salesroom.io` | rep | Sales rep (full access to all accounts) |
| `marcus.thompson@salesroom.io` | rep | Sales rep (full access to all accounts) |
| `d.park@meridianrobotics.com` | buyer | Buyer at Meridian Robotics (acc_001) |
| `p.sharma@velorahealth.com` | buyer | Buyer at Velora Health (acc_002) |
| `e.rodriguez@velorahealth.com` | buyer | Buyer at Velora Health (acc_002) |

**Password for all users:** `demo1234`

### Access Control

- **Reps** can see all accounts, contacts, opportunities, and enrichment data across the entire CRM.
- **Buyers** are scoped to their own account — they can only see their account's data. Accessing another account's resources returns `403 Forbidden`.
- **Content** is a shared library visible to all authenticated users regardless of role.

### Using the token

Include the token in the `Authorization` header on all subsequent requests:

```
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

### Get current user

```
GET /api/auth/me
Authorization: Bearer <token>
```

---

## API Endpoints

### Accounts

#### List all accounts
```
GET /api/accounts
```
**Response:**
```json
{
  "accounts": [
    {
      "id": "acc_001",
      "name": "Meridian Robotics",
      "domain": "meridianrobotics.com",
      "industry": "Manufacturing",
      "employee_count": 1500,
      "annual_revenue": "$450M",
      "hq_location": "Detroit, MI",
      "account_stage": "Active Opportunity",
      "account_owner": "Sarah Chen",
      "tech_stack": ["AWS", "Snowflake", "Kubernetes", "Terraform", "Jira"],
      "recent_news": "Opened new autonomous assembly facility in Austin, TX in Q1 2026",
      "icp_fit_score": 84,
      "created_at": "2026-07-24T09:00:00Z"
    }
  ]
}
```

#### Get a single account
```
GET /api/accounts/:id
```

---

### Contacts

#### List all contacts
```
GET /api/contacts
```
Supports optional query parameter `?account_id=acc_001` to filter by account.

#### Get contacts for an account
```
GET /api/accounts/:id/contacts
```

#### Get a single contact
```
GET /api/contacts/:id
```

**Contact response shape:**
```json
{
  "id": "con_001",
  "account_id": "acc_001",
  "first_name": "David",
  "last_name": "Park",
  "email": "d.park@meridianrobotics.com",
  "title": "VP of Engineering",
  "role": "Champion",
  "seniority": "VP",
  "phone": "+1-313-555-0142",
  "linkedin_url": "https://linkedin.com/in/davidpark",
  "last_activity_date": "2026-11-29T16:45:00Z",
  "engagement_score": 85,
  "is_primary": true
}
```

**Role values:** Champion, Economic Buyer, Technical Evaluator, End User, Executive Sponsor

**Seniority values:** C-Suite, VP, Director, Manager, IC

---

### Opportunities

#### List all opportunities
```
GET /api/opportunities
```
Supports optional query parameter `?account_id=acc_001` to filter by account.

#### Get opportunities for an account
```
GET /api/accounts/:id/opportunities
```

#### Get a single opportunity
```
GET /api/opportunities/:id
```

**Opportunity response shape:**
```json
{
  "id": "opp_001",
  "account_id": "acc_001",
  "name": "Meridian Robotics - Platform License",
  "stage": "Proposal",
  "amount": 380000,
  "currency": "USD",
  "close_date": "2027-01-16",
  "type": "New Business",
  "owner": "Sarah Chen",
  "products": ["Platform Core", "Analytics Module", "API Access"],
  "next_step": "Send revised pricing proposal by Dec 6th",
  "created_at": "2026-08-13T08:00:00Z",
  "days_in_stage": 45,
  "competitors": ["Dataloop", "Acme Platform"]
}
```

**Stage values:** Discovery, Technical Evaluation, Proposal, Negotiation

**Type values:** New Business, Expansion, Renewal

---

### Content

#### List all content
```
GET /api/content
```
Supports optional query parameters:
- `?category=Product Demo` — filter by category
- `?type=video` — filter by content type

#### Get a single content item
```
GET /api/content/:id
```

**Content response shape:**
```json
{
  "id": "cnt_001",
  "title": "Platform Overview Demo",
  "type": "video",
  "url": "https://www.youtube.com/watch?v=dQw4w9WgXcQ",
  "thumbnail_url": "https://img.youtube.com/vi/dQw4w9WgXcQ/hqdefault.jpg",
  "duration_seconds": 340,
  "category": "Product Demo",
  "tags": ["platform", "overview", "demo"],
  "description": "End-to-end walkthrough of the core platform capabilities..."
}
```

**Type values:** video, document, case_study, one_pager

**Category values:** Product Demo, Customer Story, Technical Overview, Pricing, Security

> `duration_seconds` is present for videos, `null` for other types.

> Video content links to YouTube. Documents, case studies, and one-pagers link to PDFs served by this server (see Static Content below).

---

### Enrichment

#### Get enrichment data for an account
```
GET /api/accounts/:id/enrichment
```

**Response:**
```json
{
  "account_id": "acc_002",
  "technologies": ["Azure", "Databricks", "Okta", "ServiceNow", "Splunk", "Terraform", "MongoDB"],
  "compliance_frameworks": ["HIPAA", "HITRUST CSF", "SOC 2 Type II", "ISO 27001"],
  "funding_stage": "Series D",
  "hiring_signals": [
    "VP of Information Security",
    "Cloud Security Engineer (2 openings)",
    "Senior DevOps Engineer",
    "HIPAA Compliance Manager"
  ],
  "web_traffic_trend": "Growing",
  "social_presence": {
    "linkedin": 28500,
    "twitter": 11200
  }
}
```

---

### Static Content

PDFs and thumbnail images for non-video content are generated by the server and served directly from the binary. **No authentication required.**

```
GET /static/docs/:filename.pdf
GET /static/thumbnails/:filename.svg
```

The `url` and `thumbnail_url` fields in content items point to these endpoints. For example:
- `http://localhost:8080/static/docs/case-study-apex-manufacturing.pdf`
- `http://localhost:8080/static/thumbnails/case-study-apex-manufacturing.svg`

---

## Seed Data Summary

The server comes pre-loaded with:

| Data | Count |
|---|---|
| Accounts | 3 (Manufacturing, Healthcare, Technology) |
| Contacts | 16 (across all accounts, various roles and seniority levels) |
| Opportunities | 5 (stages from Discovery to Negotiation) |
| Content Assets | 16 (5 videos, 3 case studies, 5 documents, 3 one-pagers) |
| Enrichment Records | 3 (one per account) |

---

## Error Responses

All errors return JSON with an `error` field:

```json
{ "error": "missing Authorization header" }
```

| Status Code | Meaning |
|---|---|
| 400 | Bad request (malformed JSON, missing required fields) |
| 401 | Missing or invalid auth token |
| 403 | Access denied (buyer accessing another account's data) |
| 404 | Resource not found |

---

## CORS

The server allows all origins (`*`), so you can call it from any frontend development server (e.g., `localhost:3000`, `localhost:5173`).
