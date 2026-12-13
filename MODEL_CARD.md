# 📊 SOC IDS v2 — Scientific Model Card

<div align="center">

![LightGBM](https://img.shields.io/badge/LightGBM-228B22?style=for-the-badge)
![Accuracy](https://img.shields.io/badge/Accuracy-98.68%25-success?style=for-the-badge)
![Recall](https://img.shields.io/badge/Recall-99.51%25-success?style=for-the-badge)
![F1](https://img.shields.io/badge/F1_Score-92.44%25-blue?style=for-the-badge)
![ROC](https://img.shields.io/badge/ROC_AUC-0.9993-success?style=for-the-badge)

**Machine Learning for Network Intrusion Detection**

</div>

---

## 1. Model Overview

| Property | Description |
|---|---|
| Model Name | SOC IDS v2 |
| Model Architecture | LightGBM Binary + LightGBM Multiclass + Isolation Forest |
| Primary Task | Network intrusion detection and attack classification |
| Input Data | NetFlow records |
| Numerical Features | 22 |
| Total Classes | 13 |
| Attack Categories | 12 |
| Default Threshold | 0.50 |
| Main Model | `model.joblib` |
| Application-Compatible Model | `../soc_model_ensemble.joblib` |

---

## 2. Dataset Information

| Property | Value |
|---|---|
| Source File | `allFlows.csv` |
| Total Network Flows | 39,603,674 |
| Dataset Size | 26.9 GB |
| Collection Period | March 2019; October 2019 – January 2020 |
| Total Collection Days | 50 |
| Normal Traffic | 36,423,860 (91.97%) |
| Attack Traffic | 3,179,814 (8.03%) |

### Actual Training Sample

Due to memory limitations, the current model version was trained using a stratified sample containing:

**15,013,678 network flows.**

The sample includes approximately:

- 13.8 million normal network flows.
- 1.21 million malicious network flows.
- Retained samples from rare attack categories.

The training environment had 32 GB of RAM, with approximately 18 GB available.

The complete prepared dataset is stored locally in:

```text
cache/features.parquet
```

The full dataset may be used for retraining on systems with greater computational and memory resources.

---

## 3. Supported Classes

| Class ID | Description | Severity |
|---|---|---|
| `none` | Normal Traffic | Low |
| `tcp_syn_f` | TCP SYN Flood | Critical |
| `tcp_red_w` | Red / Code Red Worm | Critical |
| `icmp_smf` | ICMP Smurf Attack | High |
| `udp_f` | UDP Flood | High |
| `tcp_land` | LAND Attack | High |
| `tcp_w32_w` | W32 / Blaster Worm | Critical |
| `icmp_f` | ICMP Flood | High |
| `http_f` | HTTP Flood | High |
| `tcp_udp_win_p` | SMB Exploitation / Worm | Critical |
| `udp_reaper_w` | Reaper IoT Worm | Critical |
| `smtp_b` | SMTP Brute Force | High |
| `udp_0` | UDP Port 0 Anomaly | Medium |

---

## 4. Feature Engineering

The model uses 22 numerical features.

```text
td
sp
dp
stos
ipkt
ibyt
same_ip
same_port
log_td
log_ipkt
log_ibyt
bytes_per_pkt
pkts_per_sec
bytes_per_sec
syn
ack
psh
rst
fin
proto_code
src_port_cat
dst_port_cat
```

### Excluded Features

The following features were excluded to reduce label leakage, campaign-specific dependencies, and compatibility issues.

#### Direct Label Leakage

- Columns 64–82.
- Columns containing explicit attack names.
- Columns containing normal or blank labels.

#### Identifiers and Temporal Information

- `ID`
- Raw timestamps after their use in data partitioning.

#### Raw Network Addresses

- `sa`
- `da`

The raw addresses were excluded after deriving the `same_ip` feature.

#### Autonomous System Identifiers

- `sas`
- `das`

These features were excluded because they were unavailable during live capture and introduced excessive dependency on campaign identity.

#### Constant Features

```text
fwd, opkt, obyt, smk, dmk,
dtos, _dir, svln, dvln,
ismc, odmc, idmc, osmc,
mpls1..10, cl, sl, al,
ra, eng, tr
```

---

## 5. Model Evaluation

### 5.1 Binary Classification

Default detection threshold:

```text
0.50
```

| Evaluation Metric | Documented Result |
|---|---:|
| Accuracy | 98.68% |
| Precision | 86.30% |
| Recall | 99.51% |
| F1-Score | 92.44% |
| Specificity | 98.61% |
| False Positive Rate | 1.39% |
| False Negative Rate | 0.49% |
| PR-AUC | 0.9918 |
| ROC-AUC | 0.9993 |

---

### 5.2 Confusion Matrix

| Actual / Predicted | Normal | Attack |
|---|---:|---:|
| Normal | 2,721,662 | 38,338 |
| Attack | 1,191 | 241,545 |

```text
True Negatives  (TN): 2,721,662
False Positives (FP):    38,338
False Negatives (FN):     1,191
True Positives  (TP):   241,545
```

---

### 5.3 Multiclass Classification

Evaluation was conducted on a 20% split of the attack sample.

| Metric | Documented Result |
|---|---:|
| Accuracy | 100.00% |
| Macro F1 | 100.00% |
| Weighted F1 | 100.00% |

### Important Evaluation Context

Attack categories in the dataset are associated with specific collection days and campaigns.

Each category may have distinctive flow characteristics, including network ports, TCP flags, and traffic volumes.

Consequently, random-split multiclass performance may be optimistic.

The reported 100% classification results must not be interpreted as a guarantee of equivalent detection performance on unseen production networks.

---

### 5.4 Per-Attack Detection Rates

Evaluation threshold: **0.50**

| Attack Class | Documented Detection Rate |
|---|---:|
| `tcp_syn_f` | 100.00% |
| `tcp_red_w` | 99.97% |
| `icmp_smf` | 99.62% |
| `udp_f` | 89.09% |
| `tcp_land` | 99.95% |
| `tcp_w32_w` | 100.00% |
| `icmp_f` | 99.72% |
| `http_f` | 84.07% |
| `tcp_udp_win_p` | 99.92% |
| `udp_reaper_w` | 98.72% |
| `smtp_b` | 95.30% |
| `udp_0` | 98.95% |

---

### 5.5 Alternative Detection Thresholds

| Operating Objective | Threshold | FPR | Recall |
|---|---:|---:|---:|
| Default Balanced | 0.50 | 1.39% | 99.51% |
| FPR ≈ 1% | 0.6255 | 1.00% | 99.01% |
| FPR ≈ 5% | 0.0060 | 4.10% | 100.00% |
| Conservative FPR ≈ 0.1% | 0.9876 | 0.10% | 87.49% |

Threshold selection involves a trade-off between detection coverage and false-positive rates.

---

## 6. Feature Importance

| Feature | Importance |
|---|---:|
| `sp` | 19.09% |
| `bytes_per_pkt` | 14.69% |
| `dp` | 11.48% |
| `ibyt` | 9.49% |
| `stos` | 7.36% |
| `bytes_per_sec` | 6.03% |
| `td` | 5.69% |
| `dst_port_cat` | 4.40% |
| `pkts_per_sec` | 4.11% |
| `ipkt` | 3.42% |

---

## 7. Model Limitations

### 7.1 Flow-Level Detection

The model analyzes network flow characteristics without inspecting packet payloads.

Consequently, application-layer attacks such as SQL injection or XSS may not be reliably detected through flow-level analysis alone.

### 7.2 Campaign-Specific Dataset

Most attack categories are concentrated within specific collection days and campaigns.

This limits meaningful temporal evaluation and generalization to previously unseen campaigns.

### 7.3 Rare Attack Categories

The following categories contain fewer than 2,000 samples in the documented dataset:

- `smtp_b`
- `udp_0`
- `udp_reaper_w`

Their performance is particularly sensitive to detection thresholds.

### 7.4 Training Sample Size

The current model was trained using approximately 15 million flows rather than the complete 39.6 million flows because of memory limitations.

### 7.5 False Positives

At the default threshold of 0.50, the documented false-positive rate is 1.39%.

Increasing the threshold to 0.9876 reduces the documented FPR to 0.10%, but decreases recall to 87.49%.

### 7.6 Probability Calibration

The `attack_score` output represents a ranking score rather than a calibrated probability.

It must not be interpreted as an absolute probability that an attack is occurring.

### 7.7 Production Readiness

Additional independent evaluation, cross-network testing, threshold tuning, and security validation are required before production deployment.

---

## 8. Intended Use

The model is intended to support:

- Security Operations Center alert triage.
- Network intrusion detection.
- Security event enrichment.
- Threat classification.
- Network anomaly investigation.
- SIEM, SOAR, and XDR integration workflows.
- Academic research.
- Defensive cybersecurity training.
- Authorized network security monitoring.

---

## 9. Non-Intended Use

The model should not be used for:

- Automatic blocking without appropriate human review.
- Sole-source security decisions in critical production environments.
- Unauthorized network surveillance.
- Interpreting attack scores as calibrated probabilities.
- Claiming guaranteed detection of unknown or zero-day attacks.

---

## 10. Responsible Deployment

Model outputs should be treated as supporting evidence rather than definitive proof of malicious activity.

Security analysts should correlate detection results with additional evidence before taking incident response actions.

Network monitoring and security investigations must be performed only within authorized environments.

---

## 11. Model Documentation

- [Main Project README](../README.md)
- [Model Usage Documentation](README.md)
- [Evaluation Metrics](metrics.json)
- [Detection Thresholds](thresholds.json)
- [Feature Schema](feature_schema.json)
- [Raw Input Schema](raw_input_schema.json)
- [Attack Class Mapping](class_map.json)

---

## 12. Developer

### Mohammed Ameen Saleh AlBareda

Cybersecurity Student | SOC Analyst Trainee | Published Researcher

Sana'a University

- GitHub: https://github.com/mohammed-albareda
- LinkedIn: https://www.linkedin.com/in/mohammed-albareda/