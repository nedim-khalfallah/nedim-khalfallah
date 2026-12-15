<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Nedim Khalfallah: AI security, O-RAN / 6G, federated learning, intrusion detection" src="assets/banner-dark.svg" width="100%">
</picture>

I am a PhD researcher at ENSI working on **trust and security in distributed multi-party LLM systems over 6G networks**, and a Teaching Assistant in software engineering at the Mediterranean Institute of Technology (MedTech, SMU), where I earned my B.S. in Software Engineering with Outstanding Honors.

My research asks what a network operator can verify about distributed learning from the network alone: which clients deviate from the protocol, and whether claimed training work was physically possible. Alongside it, I build intrusion detection systems and LLM security tooling that run outside the lab.

[![ORCID](https://img.shields.io/badge/ORCID-0009--0009--4336--4254-1F4E8C?style=flat-square&labelColor=0B1D3A&logo=orcid&logoColor=E6EDF5)](https://orcid.org/0009-0009-4336-4254)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-nediem--khalfallah-1F4E8C?style=flat-square&labelColor=0B1D3A&logo=linkedin&logoColor=E6EDF5)](https://www.linkedin.com/in/nediem-khalfallah)
[![Email](https://img.shields.io/badge/Email-nedim.khalfallah.nk%40gmail.com-1F4E8C?style=flat-square&labelColor=0B1D3A&logo=gmail&logoColor=E6EDF5)](mailto:nedim.khalfallah.nk@gmail.com)

### Research interests

Distributed LLM systems &nbsp;·&nbsp; 6G and O-RAN security &nbsp;·&nbsp; Federated learning &nbsp;·&nbsp; Network intrusion detection &nbsp;·&nbsp; AI security

---

### Research

**Passive Timing Bounds on Claimed Training Work in Federated Distillation at AI-RAN Edge Sites**<br>
N. Khalfallah, R. Boussada, L. Nasraoui, M. Guizani · *IEEE Networking Letters*, under review<br>
FLOOR lets an O-RAN operator reject tenants' training claims that their declared accelerators could not have completed in the observed time, using only passive metadata (round timing and soft-label traffic). The repository has an event-level simulator, full proofs, 28 unit tests and byte-for-byte reproducible results.<br>
[`code`](https://github.com/nedim-khalfallah/CFP-Floor) · [`proofs`](https://github.com/nedim-khalfallah/CFP-Floor/blob/master/PROOFS.md) · [`cite`](https://github.com/nedim-khalfallah/CFP-Floor/blob/master/CITATION.cff)

**UPDC: Unmasking Protocol-Deviating FL Clients using O-RAN xApp/rApp**<br>
*IEEE WCNC*, under review<br>
UPDC detects federated-learning clients that deviate from the protocol, using network metadata visible at the RAN Intelligent Controller, with calibrated false-isolation rates. It is evaluated over 30 seeds and validated on real 5G channel traces.<br>
[`code`](https://github.com/nedim-khalfallah/fl-ric-detection)

**Doctoral thesis (in progress):** *Trust and Security in Distributed Multi-Party LLM Systems over 6G Networks*, ENSI.

---

### Engineering

**Pulse: hybrid intrusion detection and prevention** · capstone, WeMake3D, 2026<br>
A two-stage NIDS/HIDS pipeline over MQTT, with a stacked ensemble (Random Forest, XGBoost and TabNet, combined by a LightGBM meta-learner) reaching 88% F1. A multi-tenant NestJS/PostgreSQL backend isolates tenants with row-level security, and a Next.js dashboard shows live alerts with GeoIP and AlienVault OTX enrichment. It ran in production for two months.<br>
[`site`](https://mediterasec.com) · [`site source`](https://github.com/nedim-khalfallah/mediterasec)

**SmartIDS: real-time network intrusion detection**<br>
Live packet capture with Scapy, extraction of the 41 NSL-KDD features per connection, and normal/malicious classification by a neural network (96.5% accuracy) or XGBoost (91.8%) on the NSL-KDD test set. Models can be switched at runtime from a Next.js dashboard.<br>
[`code`](https://github.com/nedim-khalfallah/SmartIDS-The-Packet-Sniffers)

**LLM guardrails for agent endpoints** · AI Security Engineer intern, CrossRealms International, 2025<br>
A guardrail pipeline (Python, FastAPI, Guardrails, Azure OpenAI) that blocks prompt injection, command execution and PII leakage, aligned with HIPAA security requirements, with VirusTotal checks for browser and sandbox agents.

<details>
<summary><b>More projects</b></summary>
<br>

**FlowX: demand forecasting and workforce planning** · team of 6, Scrum Master<br>
Store- and product-level sales forecasting (Random Forest, XGBoost) served by a Flask API into a Next.js/Supabase dashboard for inventory and shift planning.<br>
[`code`](https://github.com/nedim-khalfallah/flowx-dashboard)

**Firmware auto-builder** · Software Developer intern, WeMake3D, 2024<br>
A Python/Qt tool that automates Marlin firmware configuration for 3D printers through JSON-schema pipelines.

</details>

---

### Teaching

Teaching Assistant, Software Engineering, MedTech (SMU), since January 2026: lab sessions, programming and software design.
Course materials: [CS341 "Mystery Box" project](https://github.com/nedim-khalfallah/Sophomore-Final-Project-Fall-2026), a black-box exercise in inferring data-structure behaviour by experiment.

---

### Tools

**Languages:** Python, TypeScript, JavaScript, SQL, C/C++, Java<br>
**ML:** scikit-learn, XGBoost, LightGBM, TabNet, TensorFlow, pandas<br>
**Systems:** FastAPI, Flask, NestJS, Next.js, PostgreSQL, Supabase, Docker, RabbitMQ, MQTT<br>
**Security:** Scapy, Guardrails, Azure OpenAI, VirusTotal API, AlienVault OTX

<sub>Languages: Arabic (native), English and French (fluent), Dutch (intermediate).</sub>
