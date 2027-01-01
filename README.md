🛡️ AI-Powered Cyber Fraud Intelligence and Case-Linking Database

An enterprise-grade Relational Database Management System (DBMS) architecture coupled with AI-driven anomaly risk scoring, automated forensic alerting, and multi-account fraud ring (syndicate) case-linking.

Department of Computer Science and Engineering – Cyber Security

Geethanjali College of Engineering and Technology (UGC Autonomous)

Academic Year: 2026–2027

📌 Abstract

The exponential expansion of digital financial ecosystems and real-time payment networks has introduced complex vulnerabilities to global financial infrastructure. Traditional fraud detection systems rely on static, threshold-based rules and isolated data silos—resulting in high false-positive rates and an inability to detect multi-hop fraud rings operating via shared hardware.

This project bridges predictive AI risk scoring with deterministic relational database management. By combining a fully normalized 3NF SQL schema (Users, Devices, Transactions, Fraud_Alerts), strict foreign-key referential integrity, an asynchronous Python FastAPI middleware engine, and a real-time SOC Analyst Dashboard, the platform enables sub-millisecond transaction evaluation and automated syndicate case-linking.

🏗️ System Architecture

The platform follows a decoupled, three-tier enterprise architecture:

flowchart LR
    A[Presentation Layer<br/>HTML5 + Tailwind CSS + JS<br/>SOC Analyst Dashboard] -->|POST /api/v1/transaction/evaluate<br/>GET /api/dbms-data| B[Application / Middleware Layer<br/>Python FastAPI + Uvicorn<br/>AI Risk Scoring & Upsert Logic]
    B -->|PyMySQL / ACID Queries<br/>JOIN, GROUP BY, SUM, COUNT| C[(Persistence Layer<br/>MySQL 8.0 / 3NF Schema<br/>Users, Devices, Transactions, Fraud_Alerts)]


AI Risk Categorization Logic

Incoming transactions are dynamically evaluated into three operational states:

APPROVED — ai_risk_score <= 0.65 (Low risk)

STEP_UP_AUTH — 0.65 < ai_risk_score <= 0.85 (Medium risk; triggers Behavioral_Anomaly_Check alert)

BLOCKED — ai_risk_score > 0.85 (High-confidence fraud; triggers IsolationForest_Velocity_Check alert)

🗄️ Relational Database Schema (3NF)

The database enforces strict referential integrity and B-Tree indexing across four core entities:

Users (user_id PK, username, email, trust_score, kyc_status, created_at)

Devices (device_id PK, device_fingerprint_hash UNIQUE, os_type, browser, first_seen)

Transactions (transaction_id PK, sender_id FK → Users, receiver_account, amount, ip_address, device_id FK → Devices, ai_risk_score, status, timestamp)

Fraud_Alerts (alert_id PK, transaction_id FK → Transactions, rule_triggered, confidence_score, alert_payload JSON, created_at)

✨ Key Features

Real-Time Telemetry Simulator: Simulate safe, step-up, and high-risk fraudulent transactions or submit custom payloads.

Live SOC Analyst Dashboard: Three-panel monitoring view displaying recent transactions, automated fraud alerts, and live SQL LEFT JOIN / GROUP BY volumetric aggregations.

Automated Case-Linking (Syndicate Detection): Automatically identifies coordinated fraud rings when multiple distinct user accounts transact through the same physical device fingerprint.

3NF Schema Explorer: Inspect live records across all four normalized relational tables directly from the browser.

🚀 Live Web Prototype (GitHub Pages)

This repository includes a standalone, browser-ready prototype (index.html) that replicates the relational schema, foreign-key checks, AI risk-scoring engine, SQL aggregations, and localStorage persistence with zero server setup.

How to Deploy on GitHub Pages

Upload index.html and README.md to the root of your public GitHub repository.

Go to Settings → Pages.

Under Build and deployment, set Source to Deploy from a branch.

Select the main branch and / (root) folder, then click Save.

Access your live dashboard at https://<your-username>.github.io/<your-repo-name>/.

💻 Running the Full Python + MySQL Stack Locally

If you want to run the full backend stack described in the project report:

Database Setup: Run the SQL schema script in MySQL 8.0 to create fraud_intelligence_db and seed the Users table.

Install Dependencies:

pip install fastapi uvicorn pymysql pydantic


Configure Credentials: Update DB_CONFIG in app.py with your local MySQL username and password.

Start the Server:

python -m uvicorn app:app --reload --host 127.0.0.1 --port 8000


Open https://akshayavurumadla-18.github.io/cyber-fraud-intelligence/ in your browser.

👥 Project Team

Roll Number - Name

25R11A6234 - K. Vaishnavi

25R11A6247 - P. Nitya

25R11A6251 - R. Olive Ramola

25R11A6264 - V. Akshaya

Project Guide: Dr. MV Kamal, Dean

Institution: Geethanjali College of Engineering and Technology, Telangana

🌍 Sustainable Development Goals (SDGs)

SDG 8 (Decent Work and Economic Growth): Safeguards digital commerce and institutional financial assets.

SDG 9 (Industry, Innovation, and Infrastructure): Integrates modern relational DBMS, asynchronous APIs, and AI risk scoring.

SDG 16 (Peace, Justice, and Strong Institutions): Tracks digital footprints and maintains auditable forensic logs to combat cybercrime.
