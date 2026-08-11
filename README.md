# VDart Biometric Cloud Ecosystem

**Security Rules, Architecture Roadmap & RBAC Protocols**
Version 2.4 (Cloud Linked) · Status: **Production Ready**
Architecture designed & deployed by **VKV** and the Cloud Team (Mentor: Venkatesan)

---

## 1. Overview

VDart's Biometric Cloud Ecosystem is a serverless, browser-based attendance system that replaces ID-card punching with AI facial recognition, backed by GPS geofencing, real-time cloud sync, and a tiered role-based access model. There is zero physical infrastructure — capture, matching, and reporting all run client-side, with Firebase acting as the Backend-as-a-Service (BaaS) layer.

| Core Feature | How It Works | Problem Solved | Tech Stack |
|---|---|---|---|
| AI Facial Recognition | Maps 68 points on a face into a 128-d mathematical signature | Stops buddy-punching; replaces ID cards with biological proof | `face-api.js` (pre-trained, runs in-browser) |
| GPS Geofencing | Reads device location, calculates distance via Haversine formula | Stops remote punch-ins; enforces a strict 1 km perimeter | HTML5 Geolocation |
| Real-Time Cloud Sync | Phone payload instantly pushed to every connected screen | Live visibility; zero manual syncing for HR | Firebase Realtime DB (WebSockets, <200ms) |
| Data Security | Locked digital vault; backend validates identity before any read | Stops data leaks and scraping | Firebase Auth (`auth != null` enforced) |
| Automated Exports | Client-side engine converts cloud data into spreadsheets | Payroll-ready, one-click downloads | jsPDF / SheetJS |
| Serverless Cloud | App lives on a global CDN, not a physical office PC | Zero maintenance, 99.9% uptime | AWS S3 / CloudFront, Vercel, Netlify |

---

## 2. System Roadmap

1. **Edge Biometric Capture** — User opens an HTTPS link; `face-api.js` loads pre-trained AI weights into the browser and captures the face instantly on-device (zero compute cost to the server).
2. **Dual-Factor Validation** — HTML5 checks Haversine GPS distance while the AI compares the live 128-d face vector against the encrypted database signature.
3. **Real-Time Sync (BaaS)** — On acceptance, a standard JSON payload is pushed to Firebase Realtime DB; WebSockets broadcast the update to all connected Admin/Mentor dashboards in under 200ms.
4. **Reporting & Ledger** — EOD (End-of-Day) notes are filed securely. Admins extract accurate PDF/CSV ledgers directly client-side via `jsPDF`.

---

## 3. Architecture Flow

```mermaid
flowchart TD
    subgraph S1["1. Biometric Enrollment"]
        A1["Admin creates User ID & assigns role"] --> A2["User logs in (password blank on first attempt)"]
        A2 --> A3["Camera initiates: face-api.js scans 68 landmarks"]
        A3 --> A4["AI converts face to 128-d encrypted vector, saved to Firebase DB"]
    end

    subgraph S2["2. Daily Kiosk Verification"]
        B1["User clicks 'Verify & Mark Attendance'"] --> B2["HTML5 Geolocation executes (requires < 1000m)"]
        B2 --> B3["AI scans live face (anti-spoof checks)"]
        B3 --> B4{"Distance OK &<br/>Match Score ≤ 0.38?"}
        B4 -->|Yes| B5["WebSockets push 'Verified Present' to Cloud Ledger instantly"]
        B4 -->|No| B6["Blocked — manual request path"]
    end

    subgraph S3["3. EOD Privacy Workflow"]
        C1["Intern submits daily report via dashboard text box"] --> C2["Report routes strictly to assigned Mentor's dashboard"]
        C2 --> C3["Admin views EOD list, but content is blocked"]
        C3 --> C4["Admin clicks 'Request Access'"]
        C4 --> C5["Mentor receives UI ping, clicks 'Approve' to unlock EOD for Admin"]
    end

    subgraph S4["4. Manual Administration"]
        D1["User outside geofence clicks 'Manual Request'"] --> D2["Mentor reviews pending request, Approves/Rejects"]
        D3["Admin clicks directly on Calendar Date to force-edit"] --> D4["Admin enters own password; Cloud logs action as 'Admin Modified' for auditing"]
    end

    A4 -.enrolled user.-> B1
    B6 -.-> D1
```

---

## 4. Logic Rules (Block / Accept)

```mermaid
flowchart LR
    Start(["Attendance Attempt"]) --> Face{"Face Check"}

    Face -->|">1 face detected"| BlockFace["BLOCK<br/>Buddy-punching prevented"]
    Face -->|"Deviation Score > 0.38"| BlockFace2["BLOCK<br/>Not a match"]
    Face -->|"Score ≤ 0.38"| GPS{"GPS Geofence Check"}

    GPS -->|"Denied or > 1000m"| BlockGPS["BLOCK<br/>Outside perimeter"]
    GPS -->|"Admin: Geofence Exempt"| Bypass["BYPASS<br/>Admin override on profile"]
    GPS -->|"≤ 1000m from VDart HQ"| DB{"Cloud Database Check"}

    DB -->|"Public URL scraping attempt"| BlockDB["BLOCK<br/>Firebase auth != null enforced"]
    DB -->|"Verified anonymous auth token"| Accept(["ACCEPT<br/>Verified Present"])

    Bypass --> Accept
```

**Rule summary**

| # | Rule Set | Block Condition | Accept Condition |
|---|---|---|---|
| 1 | AI Anti-Spoofing | More than 1 face detected · Deviation score > 0.38 | Strict 1:1 match, score ≤ 0.38 |
| 2 | GPS Geofence | GPS denied or distance > 1000m | Distance ≤ 1000m from VDart HQ (Admin may toggle "Geofence Exempt" per profile) |
| 3 | Cloud Database | Public URL scraping (Firebase `auth != null` enforced) | Background anonymous auth token verified by Google |

**Known system limitations**
- Must run on **HTTPS** (S3+CloudFront, Vercel, Netlify) — cameras will not function otherwise.
- AI matching accuracy drops in extremely low light.
- Devices without a GPS chip (some desktops) require Manual Approval override.

---

## 5. Role-Based Access Control (RBAC)

```mermaid
graph TD
    Admin["👑 ADMIN — Tier 1"]
    Mentor["🧭 MENTOR — Tier 2"]
    Intern["🎓 INTERN — Tier 3"]

    Admin -->|"onboards / assigns"| Mentor
    Mentor -->|"onboards / assigns"| Intern

    Admin -.->|"Request Access (needs Mentor approval)"| Intern
```

| Role | Can | Cannot |
|---|---|---|
| **Intern (Tier 3)** | Punch in/out via kiosk · Submit daily EOD to assigned Mentor · View own attendance calendar | Edit any attendance data |
| **Mentor (Tier 2)** | View/export EODs for assigned team only · Approve/reject manual punch requests · Edit calendar for assigned Interns (via approval) | Edit their own calendar · View unassigned Interns |
| **Admin (Tier 1)** | Onboard/delete any user in real-time · Edit any calendar (including Mentors') · Wipe corrupted face descriptors · Request read-access to hidden EODs · Download global CSV/PDF ledger | Read Intern EODs directly without Mentor approval (privacy workflow) |

**EOD Privacy Protocol:** Admins cannot read Intern EODs directly — an EOD is only unlocked for Admin viewing after the assigned Mentor reviews the "Access Request" and clicks Approve.

---

## 6. Tech Stack Summary

| Layer | Technology |
|---|---|
| Facial Recognition | `face-api.js` (68-point landmark mapping, 128-d vector) |
| Geolocation | HTML5 Geolocation API, Haversine distance formula |
| Realtime Sync | Firebase Realtime Database (WebSockets, <200ms broadcast) |
| Auth / Security | Firebase Auth (anonymous token, `auth != null` rule enforcement) |
| Reporting / Export | `jsPDF`, SheetJS — client-side rendering, zero server load |
| Hosting | AWS S3 / CloudFront, Vercel, or Netlify (static frontend, serverless) |

---

*Architecture designed & deployed by VKV and the Cloud Team · Mentor: Venkatesan*
