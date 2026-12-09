# AI intrusion detection: live demo

- **[Live IDS console](https://shakthihs07-shs.github.io/ids-demo/live/)**: network flows scored in real time, in your browser, by a hybrid
  detector (Gradient Boosting for known attacks, Isolation Forest for attack types it never saw), with an
  analyst review queue.
- **[Live SOC console](https://shakthihs07-shs.github.io/ids-demo/soc/)**: the honeypot's attacks triaged like a security operations centre:
  Sigma detection rules every minute, incidents correlated per source network, rated and mapped to
  MITRE ATT&CK, with a recommended response for each.
- **[Live attack tracker](https://shakthihs07-shs.github.io/ids-demo/tracker/)**: real attacks on an internet-facing honeypot
  (OpenCanary on Oracle Cloud) as they happen: login attempts, scans and exploit payloads, mapped to
  MITRE ATT&CK, with IP addresses truncated and passwords never stored.
- **[Results dashboard](https://shakthihs07-shs.github.io/ids-demo/)**: model comparison on NSL-KDD and CIC-IDS2017, novel-attack detection,
  MITRE ATT&CK coverage, alert-threshold trade-off, drift, and an ISO/IEC 27001:2022 risk register.

The detector runs client-side as ONNX models in onnxruntime-web. This repository holds only the published
pages and the data they read; the source code, research, honeypot and risk assessment are in
**[shakthihs07-shs/ai-ids-iso27001](https://github.com/shakthihs07-shs/ai-ids-iso27001)**.

Data: CIC-IDS2017 (Sharafaldin, Habibi Lashkari and Ghorbani, ICISSP 2018), labels corrected by
Engelen, Rimmer and Joosen (KU Leuven, WTMC 2021) and Liu et al. (CNS 2022); NSL-KDD (Tavallaee et al.,
CISDA 2009). `live/replay.csv.gz` is a sample of 17,353 CIC-IDS2017 test flows.

Author: Shakthi H S, MSc Cybersecurity (IU Berlin).
