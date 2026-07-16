# SENTINEL — Privileged Access Misuse & Insider Threat Detection

**FinSpark'26 Cybersecurity Hackathon · Problem Statement 01**
**Team: Error404**

SENTINEL is a real-time insider threat detection and privileged access monitoring system built for banking environments. It watches privileged actions as they happen, scores them for risk using behavioral signals, alerts security teams automatically, and can lock down accounts that cross a critical risk threshold — before damage is done.

---

## The Problem

Banks give employees, contractors, vendors, and admins privileged access to do their jobs — view customer data, approve transactions, manage system configuration. The risk isn't people breaking in from outside; it's people who are already inside misusing access they were legitimately given, whether maliciously, negligently, or because their credentials were compromised.

Traditional security tools are built to stop external attackers. They're not built to notice when someone who already has a valid login starts doing something they shouldn't.

## Our Approach

SENTINEL treats every privileged action as an event worth evaluating. Instead of trusting that access = intent, it scores each action against behavioral risk signals, and responds proportionally:

```
Action performed
      ↓
Logged (who, what, when, from where)
      ↓
Evaluated against risk rules → cumulative risk score
      ↓
Score > 0  → Flagged, saved as an alert
Score ≥ 70 → Account automatically locked + email alert sent
      ↓
Security admin reviews on the dashboard → resolves or investigates
```

---

## Key Features

- **Real-time behavioral risk scoring** — every action is evaluated against multiple weighted signals, not a single hardcoded rule
- **Automatic account lockout** — accounts crossing the high-risk threshold are disabled until an administrator reviews and unlocks them (risk-based access control, not just passive logging)
- **Role-based access control (RBAC)** — JWT-secured endpoints, with admin-only routes enforced server-side
- **Automated alert delivery** — high-risk events trigger an n8n workflow that emails the affected user and/or security team automatically
- **Segregation of duties** — resolution actions are attributable to the reviewing admin; the system is designed so a user cannot quietly resolve alerts triggered by their own account
- **Full activity audit trail** — every action is logged, not just the flagged ones, giving a complete picture of privileged access over time
- **Forward-looking cryptography** — Argon2id password hashing (memory-hard, GPU/brute-force resistant), chosen as a security-conscious alternative to legacy BCrypt

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Java 21, Spring Boot 3.5 |
| Security | Spring Security, JWT (JJWT), Argon2id password hashing |
| Database | PostgreSQL, Spring Data JPA / Hibernate |
| Notifications | n8n (workflow automation) → Gmail |
| Frontend | HTML5, CSS3, Vanilla JavaScript (served same-origin via Spring Boot static resources) |
| Build tool | Maven |

---

## System Architecture

```
┌─────────────┐       JWT Auth        ┌──────────────────┐
│   Browser   │ ─────────────────────▶│   Spring Boot      │
│  Dashboard  │◀───────────────────── │   REST API          │
└─────────────┘      JSON responses    └────────┬──────────┘
                                                  │
                              ┌───────────────────┼───────────────────┐
                              ▼                   ▼                   ▼
                     ┌────────────────┐  ┌────────────────┐  ┌────────────────┐
                     │  PostgreSQL     │  │ ThreatDetection │  │  n8n Webhook    │
                     │  (users, logs,  │  │    Service       │  │  → Gmail alert  │
                     │   alerts)       │  │  (risk scoring)  │  │                 │
                     └────────────────┘  └────────────────┘  └────────────────┘
```

---

## Detection Engine — Risk Signals

Each logged action is evaluated against the following signals. Scores are cumulative; the total determines severity and whether the account gets locked.

| Signal | Condition | Score |
|---|---|---|
| Off-hours activity | Action performed between 10 PM – 6 AM | +30 |
| Privilege escalation | `STANDARD_USER` accessing a resource under `/admin/**` | +50 |
| Sensitive resource access | Access to finance/reporting/export-related resources | +35 |
| Excessive activity | More than 10 actions by the same user within 5 minutes | +25 |

**Severity mapping:**

| Score | Severity | Dashboard | Email Alert | Account Lockout |
|---|---|---|---|---|
| 0 | — | Not flagged | No | No |
| 1–29 | LOW | ✅ | ✅ | No |
| 30–49 | MEDIUM | ✅ | ✅ | No |
| 50–69 | — | ✅ | ✅ | No |
| **≥ 70** | **HIGH** | ✅ | ✅ | **Yes** |

---

## Getting Started

### Prerequisites
- Java 21+
- Maven
- PostgreSQL 14+
- (Optional) n8n instance for live email notifications

### 1. Clone and configure

Create the database:
```sql
CREATE DATABASE insider_threat_db;
```

Update `src/main/resources/application.yaml` with your local database credentials and a secure JWT secret (minimum 32 characters, not a JWT token itself):
```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/insider_threat_db
    username: postgres
    password: <your-password>

jwt:
  secret: "<a long random secret string>"
  expiration: 3600000

n8n:
  webhook-url: <your n8n production webhook URL>
```

### 2. Run the application
```bash
mvn spring-boot:run
```
On first startup, the schema is created automatically (`ddl-auto: update`) and two default accounts are seeded:

| Username | Password | Role |
|---|---|---|
| `admin` | `Admin@123` | ADMIN |
| `analyst` | `Analyst@123` | STANDARD_USER |

### 3. Open the dashboard
Navigate to **`http://localhost:8080/`** in your browser and sign in.

> ⚠️ Always access the app via `localhost:8080` — this is a Spring Boot–served single-origin application (frontend + backend share the same port). Do not open `index.html` directly from disk or via an IDE's file preview.

---

## API Reference

### Authentication
| Method | Endpoint | Description | Auth required |
|---|---|---|---|
| POST | `/auth/register` | Register a new user | No |
| POST | `/auth/login` | Log in, returns JWT | No |

### Access Logging
| Method | Endpoint | Description | Auth required |
|---|---|---|---|
| POST | `/logs` | Log a privileged action; triggers risk evaluation | Yes |
| GET | `/logs` | Retrieve full activity log (flagged and normal) | Yes |

### Alerts
| Method | Endpoint | Description | Auth required |
|---|---|---|---|
| GET | `/alerts` | Retrieve all flagged alerts | Yes |
| GET | `/alerts/unresolved` | Retrieve only unresolved alerts | Yes |
| PATCH | `/alerts/{id}/resolve` | Mark an alert as resolved | Yes |

### Admin
| Method | Endpoint | Description | Auth required |
|---|---|---|---|
| GET | `/admin/users` | List all users | ADMIN role |
| PATCH | `/admin/users/{username}/unlock` | Unlock a locked account | ADMIN role |

### Sample request — log an action
```http
POST /logs
Authorization: Bearer <jwt-token>
Content-Type: application/json

{
  "action": "MODIFY_USER_ROLE",
  "resource": "/admin/users/roles"
}
```

---

## Security Design Notes

- **Stateless JWT authentication** — no server-side sessions; every request is independently verified via signed token
- **Argon2id password hashing** — memory-hard hashing algorithm, more resistant to GPU-based brute-force attacks than BCrypt
- **Role-based endpoint protection** — enforced in `SecurityConfig`, not just hidden in the UI; `/admin/**` is rejected server-side for non-admin tokens regardless of what the client sends
- **No sensitive data exposure** — response DTOs strip password hashes from every API response; raw entities are never returned directly
- **Consistent JSON error handling** — a global exception handler ensures every failure mode (validation, auth, not-found, server error) returns a predictable JSON shape instead of leaking stack traces

---

## Notification Flow (n8n)

1. `ThreatDetectionService` flags an action and creates an alert
2. A webhook payload (user, action, risk reason, severity, timestamp, IP) is sent to n8n
3. n8n's workflow checks conditions and routes to a Gmail node
4. An email is sent to the affected user / security team
5. On successful delivery, the alert is marked `notified: true` with a timestamp, visible on the dashboard's Notification Log

---

## Known Limitations & Future Scope

Being transparent about scope, given the hackathon timeframe:

- **Detection is rule-based, not machine-learned.** The current engine uses weighted heuristic signals rather than a trained behavioral model. A natural next step is training an anomaly-detection model on historical access patterns per user, rather than fixed global thresholds.
- **True post-quantum cryptography is not yet implemented.** Argon2id was chosen as a forward-compatible, brute-force-resistant hashing algorithm; full post-quantum key exchange (e.g. CRYSTALS-Kyber) would require specialized libraries and is scoped as future work.
- **No self-resolution restriction yet enforced at the API layer** — recommended segregation-of-duties control (users cannot resolve alerts triggered by their own account) is designed but pending full implementation.
- **Synthetic data only** — resource paths represent access patterns symbolically (e.g. `/admin/users`); no real or Kaggle-sourced banking data is used or required, since the system monitors access behavior, not the underlying data itself.

---

## Team

**Error404** — FinSpark'26 Cybersecurity Hackathon

---

## License

Built for hackathon evaluation purposes.
