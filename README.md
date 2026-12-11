# Vaaris — Digital Legacy Management

Vaaris helps people document what should happen to their digital assets and how trusted nominees can receive access. It includes an encrypted vault, a digital-asset inventory, nominee planning, recovery workflows, and an evidence-led proof-of-death review flow.

## Features

- **Account-specific setup:** Registration creates an empty account. Example nominees and assets are available only in the explicitly selected demo account.
- **Legacy planner and graph:** Track accounts, subscriptions, cloud storage, domains, wallets, important files, actions, and nominee assignments. The graph uses only the inventory you enter; Vaaris does not scan private accounts.
- **Proof-of-death review:** Record independent evidence references, compare corroborating and conflicting findings, request human review, and record an approval or rejection with a hash-linked audit trail. Beneficiary-facing proof contains the decision hash, not source documents.
- **Encrypted vault:** Sensitive fields are encrypted in the browser before upload. The API stores ciphertext and nominee-sealed recovery shares.
- **Adaptive trustee recovery:** Split the vault key across 2–5 nominees with a threshold from 2 up to the share count. Changing an existing vault's policy requires recovering it and rotating the encryption key and all shares together.
- **Nominees and heir portal:** Assign assets, manage access instructions, and provide a nominee-facing portal.
- **Verification triggers and notifications:** Explore the multi-stage handover flow and notification integrations/simulator.

## User flow

```mermaid
flowchart TD
    A[Register or sign in] --> B[Document assets]
    B --> C[Add nominees and assign assets]
    C --> D[Create encrypted vault]
    D --> E[Choose trustee count and recovery threshold]
    E --> F[Encrypt data in browser and seal one share per nominee]
    F --> G[Store ciphertext and sealed shares on API]
    B --> H[Review digital legacy graph]
    I[Add independent evidence references] --> J[Compare evidence and flag conflicts]
    J --> K[Request human review]
    K --> L[Record approval or rejection and audit proof]
    L --> M[Share decision proof without source documents]
```

## Local development

### Requirements

- Python 3.11 or newer
- Node.js 18 or newer and npm

### Backend

```bash
cd backend
pip install -r requirements.txt
python -m uvicorn app.main:app --reload --port 8000
```

The API creates its configured database on startup. Configure database and optional integration credentials through environment variables; do not commit `.env` files.

### Frontend

In another terminal:

```bash
cd frontend
npm install
npm run dev
```

### 3. Open in Browser

- **Frontend**: http://localhost:5173
- **Backend API Docs**: http://localhost:8000/docs

### 4. Demo Login

- **Email**: himangi@example.com
- **Password**: legacy2026
- Or click **"Try the demo account"** button for instant access

---

## Complete User Flow

```
Login -> Dashboard Overview -> Add Digital Asset -> Add Nominee
-> Create Legacy Plan -> Configure Shamir Vault (3-way split)
-> Simulate Trigger (4 stages) -> WhatsApp Notification
-> Heir Portal View -> Acknowledge Custody
```

---

## Twilio WhatsApp Setup (Optional)

1. Create a Twilio account at https://www.twilio.com
2. Enable the WhatsApp Sandbox
3. Copy your credentials to `.env`:

```env
TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_AUTH_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_WHATSAPP_NUMBER=+14155238886
```

If Twilio is not configured, the app uses a high-fidelity in-browser WhatsApp simulator.

---

## Supabase Setup (Optional)

1. Create a project at https://supabase.com
2. Run `database/supabase_schema.sql` in the SQL Editor
3. Update `.env`:

```env
DATABASE_TYPE=supabase
DATABASE_URL=postgresql://postgres:[PASSWORD]@db.[REF].supabase.co:5432/postgres
```

---

## Project Structure

```
vaaris/
+-- backend/
|   +-- app/
|   |   +-- main.py              # FastAPI server
|   |   +-- config.py            # Environment settings
|   |   +-- database.py          # SQLAlchemy engine
|   |   +-- models.py            # ORM models
|   |   +-- schemas.py           # Pydantic schemas
|   |   +-- auth.py              # JWT + bcrypt auth
|   |   +-- seed_data.py         # Demo data seeder
|   |   +-- services/
|   |   |   +-- shamir.py        # Shamir Secret Sharing (GF 2^521-1)
|   |   |   +-- notification_service.py
|   |   |   +-- verification_engine.py
|   |   +-- routers/             # REST API endpoints
|   +-- requirements.txt
+-- frontend/
|   +-- src/
|   |   +-- components/          # Sidebar, Header, Modals
|   |   +-- pages/               # All application pages
|   |   +-- context/             # Auth state management
|   |   +-- services/            # API client
|   |   +-- App.jsx              # Root with cursor glow
|   +-- package.json
|   +-- tailwind.config.js
|   +-- vite.config.js
+-- database/
|   +-- supabase_schema.sql      # PostgreSQL schema with RLS
|   +-- seed_demo.sql
+-- .env.example
+-- README.md
```

---

## Security Principles

- Zero plain-text storage of third-party account passwords
- All access directives use recovery codes, Shamir shares, or safe deposit references
- JWT bearer token authentication with configurable expiry
- Environment variables for all secrets
- Row Level Security (RLS) policies for Supabase deployment

---

## Hackathon Presentation Pitch

**Problem**: When someone passes away, their digital life (emails, social media, cloud files, crypto wallets) remains locked and inaccessible. Physical estates have legal frameworks; digital estates do not.

**Solution**: Vaaris is a privacy-first digital legacy vault that uses Shamir's Secret Sharing cryptography to split recovery secrets across multiple trustees. A 4-stage posthumous verification pipeline ensures no premature handover, and WhatsApp notifications keep nominees informed.

**Innovation**: Real mathematical cryptography (Mersenne prime field polynomial interpolation) applied to estate planning - not just a CRUD app.

---

Built with care for hackathon judges. Every button works. Every flow is real.

**Vaaris** - Your Data. Your Wishes. Your Legacy.
