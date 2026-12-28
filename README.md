<div align="center">

# ♻️ GREENLINK

### Connecting people, skills, and responsibility in e-waste management

[![Concept](https://img.shields.io/badge/Status-Concept_Prototype-15803d?style=for-the-badge)](https://github.com/)
[![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=for-the-badge&logo=vite&logoColor=FFD62E)](https://vite.dev)
[![License](https://img.shields.io/badge/License-Apache_2.0-F59E0B?style=for-the-badge)](LICENSE)

**Repair before recycling. Recover responsibly. Make every lifecycle visible.**

</div>

---

> [!IMPORTANT]
> **GreenLink is an interface and interaction concept—not a live working e-waste management system.**
>
> It demonstrates how a connected circular-economy network could look. It does not provide real authentication, document verification, blockchain records, government approvals, payments, geolocation-based partner matching, or a persistent database. Profiles, devices, jobs, inventory, analytics, certificates, and partner details are represented with in-browser demo state and sample data.

## 🌱 The idea

An old phone should not automatically mean discarded electronics.

Its repairable parts could return to use. Its hazardous material should be handled safely. Its recovered metals could enter the next manufacturing cycle. At every stage, the origin and outcome should remain visible.

**GreenLink imagines one digital ecosystem for that journey.**

The concept focuses on reducing informal disposal and isolated decision-making by bringing consumers, repair professionals, recyclers, and public or NGO oversight into a shared experience. Its goal is simple:

> **Keep devices useful for longer, and make responsible end-of-life recovery the easier choice.**

GreenLink is built around a **repair-first, traceability-aware, circular lifecycle**:

```mermaid
flowchart LR
    C["Citizen / Consumer"] -->|register device| D["Device assessment"]
    D -->|repair feasible| T["Verified technician"]
    D -->|not repairable| R["Certified recycler"]
    T -->|repair verified| U["Useful life extended"]
    T -->|EOL declared| R
    R -->|material recovery| M["Secondary raw materials"]
    M -->|manufacturing re-entry| I["Circular industry"]
    C -.->|track impact| P["GreenLink impact view"]
    G["NGO / Municipality"] -.->|monitor and review| P

    style C fill:#ecfdf5,stroke:#059669,color:#064e3b
    style T fill:#eff6ff,stroke:#2563eb,color:#1e3a8a
    style R fill:#eff6ff,stroke:#0284c7,color:#164e63
    style G fill:#f8fafc,stroke:#334155,color:#0f172a
```

---

## 👥 Built for four stakeholder groups

<table>
<tr>
<td width="50%" valign="top">

### 🌿 Citizens and consumers

The device owner is the starting point of the lifecycle.

- Register a device category, model, age, and issue
- View a repair-feasibility indication
- Choose between repair, recycling, or end-of-life routing
- Explore nearby partner interfaces
- Track device states and historical activity
- Earn concept-level green points, ranks, and rewards
- Create or view simple impact certificates

**Primary need:** a clear, responsible next step without needing technical expertise.

</td>
<td width="50%" valign="top">

### ⚡ Repair technicians

Technicians extend product life and document work.

- Review available repair requests
- Move accepted work into a guided workbench
- Inspect devices and record repair notes
- Track used replacement parts
- Finalize a repair or end-of-life decision
- View concept lifecycle records and certificates
- Monitor inventory and restock needs

**Primary need:** structured jobs, useful part context, and a clear final status.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🛡️ Recyclers and recovery facilities

Recycler views represent the responsible recovery side of the network.

- Accept inbound shipments
- Manage disassembly and material-recovery batches
- Review hazardous material categories
- Observe live-style processing telemetry
- Audit recovered materials
- Track commodity stock and warehouse utilization
- Generate concept compliance reports

**Primary need:** a controlled recovery workflow with visible processing outcomes.

</td>
<td width="50%" valign="top">

### 🏛️ NGOs and municipalities

Public-interest stakeholders provide oversight and ecosystem context.

- Review regional impact and network-node metrics
- Monitor logistics and restock requests
- View community contribution leaders
- Inspect node and facility information
- Explore simulated audit trails
- Generate downloadable concept reports
- Support a circular-economy policy environment

**Primary need:** transparent, useful indicators across an entire region.

</td>
</tr>
</table>

---

## 🔄 How the concept flows

### 1. Device intake

A citizen enters basic device information:

- Category
- Device type
- Age
- Existing condition or fault

The interface then presents a repair-feasibility category based on the entered information. This is a **demo decision aid**, not a technical diagnosis or professional repair estimate.

### 2. Lifecycle choice

The citizen can move toward:

| Action | Concept outcome |
|---|---|
| **Repair** | Device enters the technician workflow |
| **Recycle** | Device enters secure logistics and recovery |
| **Declare EOL** | Device is routed toward specialized material recovery |

### 3. Professional execution

Technicians and recyclers receive separate operational views. The concept separates useful-life extension from material recovery, making it possible to evaluate whether a device should be repaired or responsibly dismantled.

### 4. Verification and reporting

The interface demonstrates lifecycle status changes, signed-record visuals, certificates, analytics, and audit trails. These are **UI simulations** and should not be interpreted as cryptographic, regulatory, or legally issued records.

### 5. Circular impact

Concept metrics help show:

- Diverted or recovered weight
- Repaired devices
- Hazardous materials handled
- Recovered secondary materials
- CO₂e prevention estimates
- Community participation

Every number in the current interface is illustrative.

---

## ✨ Interface features

### For citizens

- Role-based dashboard and profile setup
- Guided device registration
- Repair vs. recycling decision support
- Simulated nearby recycler discovery
- Device and service-status tracking
- Green points, rank, and referral interactions
- Impact-history and certificate views
- Dedicated end-of-life confirmation flow

### For technicians

- Partner verification demonstration
- Job requests and acceptance
- Workbench and step-based repair progress
- Service notes and replacement-part selection
- Repair/EOL confirmation dialogs
- Work history and concept certificate display
- Inventory thresholds and restock requests

### For recyclers

- Processing-batch management
- Inbound shipment acceptance
- Disassembly and material-recovery stages
- Environmental telemetry presentation
- Material warehouse overview
- Commodity inventory and export actions
- Compliance and audit interface

### For NGOs and municipalities

- National- and regional-style impact indicators
- Performance chart visualization
- Node status and utilization summaries
- Restock approval and dispatch simulation
- Citizen leaderboard and recognition views
- Metric methodology explanations
- Concept policy-report export

### Shared interface

- Four role profiles plus a public network directory
- Partner filtering and nearby-node presentation
- User notifications and profile settings
- Responsive Tailwind CSS interface
- Geolocation permission flow for demo matching
- React state transitions and animated workflows

---

## 🧭 Stakeholder relationship

```mermaid
flowchart TB
    subgraph PEOPLE["People & Partners"]
        C["Citizens"]
        T["Technicians"]
    end

    subgraph RECOVERY["Recovery Infrastructure"]
        R["Recycler Facilities"]
        L["Logistics"]
    end

    subgraph OVERSIGHT["Public Oversight"]
        G["Municipalities"]
        N["NGOs"]
    end

    C -->|devices| T
    C -->|disposal requests| R
    T -->|repair outcome / EOL| R
    R -->|materials| L
    L -->|secondary materials| Industry["Manufacturing"]
    G <--> |policy and reporting| R
    N <--> |community coordination| C
    G -->|review| T
    N -->|review| T

    style PEOPLE fill:#f0fdf4,stroke:#16a34a
    style RECOVERY fill:#eff6ff,stroke:#2563eb
    style OVERSIGHT fill:#f8fafc,stroke:#475569
```

---

## 🧪 Honest status and limitations

GreenLink is intentionally focused on **concept validation and interface exploration**.

| Area | Current state |
|---|---|
| Authentication | Front-end demo flow only |
| Database | None; state is held in React components |
| Persistence | Data resets when the page/session is refreshed |
| Identity verification | UI walkthrough with a demo bypass |
| Geolocation | Browser permission may be requested, but partner matches are sample data |
| Jobs and logistics | Simulated state changes |
| Certificates | Visual concept records, not legal or cryptographic certificates |
| Analytics | Illustrative figures and animated demo values |
| AI | No AI service is required or integrated |
| External data | No live government, recycling, or commodity feed |
| Payments or rewards | No real money or redeemable assets |
| Public deployment | Not ready for real citizen or regulated-industry data |

The project does **not** currently claim to be officially connected with any government department, municipality, recycler association, or certification authority.

---

## 🛠️ Technology

| Technology | Purpose |
|---|---|
| React 19 | Component-based interactive UI |
| TypeScript | Shared types and application structure |
| Vite | Development server and production build |
| Tailwind CSS | Utility-first styling loaded in the browser |
| React state | Local demo interactions and dashboard workflows |
| Browser Geolocation API | Permission flow for nearby-search demos |
| Mermaid | Concept and lifecycle diagrams in this README |

### Project structure

```text
Greenlink/
├── App.tsx                 # Main role and view routing
├── index.tsx               # React entry point
├── index.html              # Vite HTML shell and Tailwind setup
├── metadata.json           # App metadata and permissions
├── types.ts                # Shared roles and domain types
├── components/
│   ├── LandingPage.tsx     # Public landing experience
│   ├── AuthPage.tsx        # Role-selection demonstration
│   ├── ConsumerDashboard.tsx
│   ├── TechnicianDashboard.tsx
│   ├── RecyclerDashboard.tsx
│   ├── NGODashboard.tsx
│   ├── NetworkView.tsx
│   ├── VerificationGate.tsx
│   ├── Navigation.tsx
│   └── ProfileSettings.tsx
├── package.json
├── vite.config.ts
└── README.md
```

---

## 🚀 Run the concept locally

### Requirements

- Node.js 18 or newer
- npm

### Installation

```bash
git clone <your-greenlink-repository-url>
cd Greenlink
npm install
npm run dev
```

Open the local URL printed by Vite. The development server commonly runs at:

```text
http://localhost:5173
```

### Available commands

| Command | Purpose |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the built application |

No API key or environment variable is required for the current interface.

---

## 🧪 Ways to explore

1. Open the landing page and choose a stakeholder role.
2. Complete the demo role-selection flow.
3. Explore the citizen dashboard and register a sample device.
4. Try a repair-feasibility or end-of-life interaction.
5. Open the network view and test the nearby-search interface.
6. Return to the role workflow to explore technician or recycler operations.
7. Open the NGO/municipality view to inspect concept governance features.

For professional roles, the verification gate includes a **demo bypass** for reviewing the interface without a real approval process.

---

## 🗺️ Path toward a real product

Before GreenLink could become an operational platform, a future implementation would need:

- [ ] A real identity and role system
- [ ] Document verification performed by an authorized reviewer
- [ ] A secure backend and persistent database
- [ ] Verified technician and recycler registries
- [ ] Device-level lifecycle records and tamper-evident audit history
- [ ] Live pickup, transit, repair, and recovery status updates
- [ ] Data protection and explicit consent controls
- [ ] Accredited hazardous-waste handling workflows
- [ ] Reliable material, carbon, and impact methodology
- [ ] Real geolocation and partner availability
- [ ] Role-specific permissions and audit logs
- [ ] Payments, incentives, or green-credit governance if required
- [ ] Accessibility, multilingual support, and low-connectivity modes
- [ ] Pilot testing with citizens, repair shops, recyclers, NGOs, and authorities

The current concept should help teams ask the right product questions before infrastructure and real-world integrations are built.

---

## 🛡️ Safety and responsibility

Do not enter real personal information, government IDs, licenses, payment details, or confidential asset inventories into this prototype.

The interface is not a repair manual, environmental accounting system, waste-management authorization, or legal compliance tool. Real repair, hazardous-material handling, data destruction, and e-waste transfer decisions must follow local rules and qualified professional procedures.

---

## 🤝 Contributing

Feedback is welcome, especially around:

- Circular-economy workflows
- Citizen usability
- Technician and recycler operations
- Municipal reporting needs
- Accessibility and mobile behavior
- Realistic data models
- Safe and responsible verification concepts

Before submitting a change:

```bash
npm run build
```

Keep the concept honest: UI demonstrations should be clearly distinguished from real systems, records, approvals, or live data.

---

## 📄 License

This project is licensed under the [Apache License 2.0](LICENSE).

Third-party libraries, fonts, icons, and external assets may have their own licenses.

---

<div align="center">

### Less waste. Longer use. Responsible recovery.

**GreenLink — a concept for a circular e-waste ecosystem.**

</div>
