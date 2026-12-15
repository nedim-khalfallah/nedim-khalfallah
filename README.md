<img src="assets/hero.svg" width="100%" alt="Nedim Khalfallah: researcher, engineer, teacher. On the security of distributed learning over 6G and O-RAN, and on the systems that keep watch over real networks. PhD researcher at ENSI, Teaching Assistant at MedTech, software engineer.">

<p align="center">
  <a href="https://orcid.org/0009-0009-4336-4254"><img src="https://img.shields.io/badge/ORCID-0009--0009--4336--4254-B08D57?style=flat-square&labelColor=3E5C4A&logo=orcid&logoColor=F4EBD8" alt="ORCID 0009-0009-4336-4254"></a>
  <a href="https://www.linkedin.com/in/nedim-khalfallah"><img src="https://img.shields.io/badge/LinkedIn-nedim--khalfallah-B08D57?style=flat-square&labelColor=3E5C4A&logo=linkedin&logoColor=F4EBD8" alt="LinkedIn"></a>
  <a href="mailto:nedim.khalfallah.nk@gmail.com"><img src="https://img.shields.io/badge/Email-write%20to%20me-B08D57?style=flat-square&labelColor=3E5C4A&logo=gmail&logoColor=F4EBD8" alt="Email nedim.khalfallah.nk@gmail.com"></a>
</p>

<img src="assets/charter.svg" width="100%" alt="The charter of Nedim Khalfallah. Who: researcher at ENSI, teacher at MedTech, engineer. Quest: trust and security in distributed multi-party LLM systems over 6G. Research: FLOOR and UPDC, two papers under review. Engineering: Pulse in production, LLM guardrails, SmartIDS, FlowX. Teaching: software engineering, 6 classes, 31 teams, 31 mystery boxes. Tongues: Arabic, English, French, Dutch.">

I work in three crafts at once. As a **researcher**, I study what an operator can prove about distributed learning from the network alone. As an **engineer**, I build security systems that run in production. As a **teacher**, I help undergraduates learn to build software.

<img src="assets/scene-research.svg" width="100%" alt="Chapter I, Research: an observatory under a night sky where stars are linked into a federation; one star turns red.">

<p align="center">
  <a href="https://github.com/nedim-khalfallah/CFP-Floor"><img src="assets/card-floor.svg" width="49%" alt="FLOOR: an hourglass runs out before the claimed training work could be done, and the claim is sealed as denied"></a>
  <a href="https://github.com/nedim-khalfallah/fl-ric-detection"><img src="assets/card-updc.svg" width="49%" alt="UPDC: messengers ride to the RIC; one keeps the wrong hours and its village is marked"></a>
</p>

- **[FLOOR](https://github.com/nedim-khalfallah/CFP-Floor)**: *Passive Timing Bounds on Claimed Training Work in Federated Distillation at AI-RAN Edge Sites*. N. Khalfallah, R. Boussada, L. Nasraoui, M. Guizani. IEEE Networking Letters, under review. It has an event-level simulator, full [proofs](https://github.com/nedim-khalfallah/CFP-Floor/blob/master/PROOFS.md), 28 tests and byte-for-byte reproducible results.
- **[UPDC](https://github.com/nedim-khalfallah/fl-ric-detection)**: *Unmasking Protocol-Deviating FL Clients using O-RAN xApp/rApp*. IEEE WCNC, under review. It runs 30 seeds and is validated on real 5G channel traces.
- **PhD thesis (in progress):** *Trust and Security in Distributed Multi-Party LLM Systems over 6G Networks*, ENSI.

<img src="assets/scene-engineering.svg" width="100%" alt="Chapter II, Engineering: a forge and watermill in a valley at sunset, sparks flying, a beacon lit on the ridge.">

<img src="assets/road.svg" width="100%" alt="The engineer's road: 2024 WeMake3D, firmware auto-builder; 2025 CrossRealms, LLM guardrails for agents; 2026 Pulse, an IDPS in production; 2026 onward MedTech, teaching the craft.">

<p align="center">
  <a href="https://mediterasec.com"><img src="assets/card-pulse.svg" width="32%" alt="Pulse: a watchtower whose beacon flares when an intruder approaches"></a>
  <a href="https://github.com/nedim-khalfallah/SmartIDS-The-Packet-Sniffers"><img src="assets/card-smartids.svg" width="32%" alt="SmartIDS: the portcullis drops on a malicious cart"></a>
  <img src="assets/card-guardrails.svg" width="32%" alt="Guardrails: arrows glance off a heraldic shield">
</p>

- **[Pulse](https://mediterasec.com)**, hybrid intrusion detection and prevention (capstone with WeMake3D, 2026). It runs a two-stage NIDS/HIDS pipeline over MQTT: Random Forest, XGBoost and TabNet combined by a LightGBM meta-learner, at **88% F1**, on a multi-tenant NestJS/PostgreSQL backend with row-level security, and a Next.js console adds GeoIP and AlienVault OTX enrichment. In two months of production it flagged **140+ security alerts**.
- **LLM guardrails**, AI Security Engineer intern at CrossRealms International (2025). I built a pipeline (Python, FastAPI, Guardrails, Azure OpenAI) that blocks prompt injection, command execution and PII leakage at agent endpoints, aligned with HIPAA requirements. It also checks browser and sandbox agents against VirusTotal.
- **[SmartIDS](https://github.com/nedim-khalfallah/SmartIDS-The-Packet-Sniffers)**, real-time network intrusion detection. It captures live packets with Scapy, extracts the 41 NSL-KDD features per connection, and classifies with a neural network (96.5% accuracy) or XGBoost (91.8%) on the NSL-KDD test set. Models can be hot-swapped from a Next.js dashboard.
- **Firmware auto-builder**, Software Developer intern at WeMake3D (2024). A Python/Qt/PostgreSQL tool that automates Marlin firmware builds through JSON-schema pipelines. It cut 3D printer configuration time by 80%.

<details>
<summary><b>More from the workshop</b></summary>
<br>

- **[FlowX](https://github.com/nedim-khalfallah/flowx-dashboard)**: demand forecasting (Random Forest, XGBoost) served by a Flask API into a Next.js/Supabase dashboard for inventory and shift planning. Team of 6; I was Scrum Master.
- **[MediteraSec](https://github.com/nedim-khalfallah/mediterasec)**: the bilingual (EN/FR) Next.js site for Pulse, with a Supabase-backed waitlist and contact flow.

</details>

<img src="assets/scene-teaching.svg" width="100%" alt="Chapter III, Teaching: an academy on a hill above morning mist, students walking up the path.">

<a href="https://github.com/nedim-khalfallah/Sophomore-Final-Project-Fall-2026"><img src="assets/card-teaching.svg" width="100%" alt="CS341 Mystery Box: letters go into a locked chest and come out in another order until the law is deciphered. 6 sophomore classes, 31 teams, 31 unique boxes."></a>

I'm a Teaching Assistant in Software Engineering at MedTech (SMU), since January 2026. I run the labs where students learn to program, design and debug, and I help prepare and assess the courses.

**[CS341 · The Mystery Box](https://github.com/nedim-khalfallah/Sophomore-Final-Project-Fall-2026)**: a final project I built for six sophomore classes.
- Each of the **31 teams gets its own compiled `MysteryBox`**, with five methods (`put`, `take`, `peek`, `size`, `isEmpty`) and a hidden rule. No two boxes are the same, and decompiling is off-limits.
- Teams work like scientists: they design experiments in `Probe.java`, log what the box does, and write a spec of its behaviour.
- Then they **rebuild it in `MyBox.java` using only the Stack and Queue classes from Labs 6 and 7**: no arrays, no collections.
- The repository ships setup guides for the JDK, the terminal, Eclipse and VS Code, so every student can get running on their own machine.

<img src="assets/divider.svg" width="100%" alt="">

<h3 align="center">IV · The Armoury</h3>

| Craft | Tools |
|---|---|
| **Languages** | Python · TypeScript · JavaScript · SQL · C/C++ · Java |
| **Machine learning** | scikit-learn · XGBoost · LightGBM · TabNet · TensorFlow · pandas |
| **Backend & web** | FastAPI · Flask · NestJS · Next.js · React |
| **Data & infrastructure** | PostgreSQL · Supabase · Docker · RabbitMQ · MQTT |
| **Security** | Scapy · Guardrails · VirusTotal API · AlienVault OTX · Azure OpenAI |
| **Tongues** | Arabic · English · French · Dutch (intermediate) |

<img src="assets/footer.svg" width="100%" alt="Finis. Thank you for reading.">
