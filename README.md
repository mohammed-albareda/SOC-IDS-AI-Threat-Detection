# 🧠 SOC IDS v2 — Machine Learning Model Documentation

<div align="center">

![LightGBM](https://img.shields.io/badge/LightGBM-228B22?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-FF6F00?style=for-the-badge)
![Network Security](https://img.shields.io/badge/Network_Security-005571?style=for-the-badge)

**Network Intrusion Detection | Model Inference | Anomaly Detection**

</div>

---

## 📖 Overview

SOC IDS v2 provides a machine learning-based network intrusion detection engine operating on network flow records.

The detection engine consists of:

- **LightGBM Binary Model:** Classifies traffic as normal or malicious.
- **LightGBM Multiclass Model:** Identifies one of 12 attack categories.
- **Isolation Forest:** Provides an additional anomaly detection layer for unusual network behavior.

Anomaly detection may help identify previously unseen behavior, but does not guarantee zero-day attack detection.

---

## 🧠 Model Specifications

| Property | Value |
|---|---|
| Binary Model | LightGBM |
| Multiclass Model | LightGBM |
| Anomaly Model | Isolation Forest |
| Numerical Features | 22 |
| Total Classes | 13 |
| Default Threshold | 0.50 |
| Main Model File | `model.joblib` |

---

## ⚙️ Quick Start

Run the following commands from the repository root.

### CSV Prediction

```bash
python predict.py --input flows.csv --output predictions.csv
```

### JSON Prediction

```bash
python predict.py --input flow.json --format json
```

### Custom Detection Threshold

```bash
python predict.py --input flows.csv --threshold 0.90 --output predictions.csv
```

---

## 📥 Required Input Fields

Raw network flow input must contain:

```text
td, sa, da, sp, dp, pr,
_flag1, _flag2, _flag3,
_flag4, _flag5, _flag6,
stos, ipkt, ibyt
```

A sample input template is available at:

[Feature Template](examples/feature_template.csv)

---

## 🐍 Python API

```python
from predict import SocIDSModel

model = SocIDSModel.load("soc_ids_v2/model.joblib")

result = model.predict_one({
    "td": "0.0",
    "sa": "10.0.0.1",
    "da": "10.0.0.2",
    "sp": "54321",
    "dp": "80",
    "pr": "TCP",
    "_flag1": ".",
    "_flag2": "A",
    "_flag3": "P",
    "_flag4": ".",
    "_flag5": "S",
    "_flag6": ".",
    "stos": "0",
    "ipkt": "5",
    "ibyt": "260"
})

print(result["attack_type_ar"])
print(result["severity"])
```

---

## 🌐 REST API

### Prediction Endpoint

```http
POST /api/predict
Content-Type: application/json
```

### Example Request

```json
{
  "threshold": 0.5,
  "features": {
    "td": "0.0",
    "sa": "10.0.0.1",
    "da": "10.0.0.2",
    "sp": "54321",
    "dp": "80",
    "pr": "TCP",
    "_flag1": ".",
    "_flag2": "A",
    "_flag3": "P",
    "_flag4": ".",
    "_flag5": "S",
    "_flag6": ".",
    "stos": "0",
    "ipkt": "5",
    "ibyt": "260"
  }
}
```

### Documented Example Response

```json
{
  "is_attack": true,
  "attack_score": 0.9939,
  "attack_type": "tcp_w32_w",
  "attack_type_ar": "دودة W32/Blaster",
  "severity": "critical",
  "confidence": 1.0,
  "recommended_action": "عزل المنفذ 4444 وفحص المضيفين المصابين"
}
```

Actual predictions depend on the model, input data, and configured threshold. Recommended actions require analyst review.

---

## 📂 Model Artifacts

| File | Description |
|---|---|
| `model.joblib` | Complete machine learning model package |
| `binary_model.txt` | Portable LightGBM binary model |
| `multi_model.txt` | Portable LightGBM multiclass model |
| `iso_model.joblib` | Isolation Forest model |
| `feature_schema.json` | Engineered feature definitions |
| `raw_input_schema.json` | Raw input field definitions |
| `model_feature_schema.json` | Model features, classes, and descriptions |
| `class_map.json` | Attack classifications and severity |
| `thresholds.json` | Detection threshold configurations |
| `metrics.json` | Model evaluation metrics |
| `MODEL_CARD.md` | Scientific model documentation |
| `examples/` | Sample network flows and predictions |
| `reports/` | Generated evaluation reports |

---

## 📊 Detection Thresholds

| Operating Mode | Threshold | FPR | Recall |
|---|---:|---:|---:|
| Default Balanced | 0.50 | 1.39% | 99.51% |
| FPR ≈ 1% | 0.6255 | 1.00% | 99.01% |
| FPR ≈ 5% | 0.0060 | 4.10% | 100.00% |
| Conservative FPR ≈ 0.1% | 0.9876 | 0.10% | 87.49% |

The default detection threshold is **0.50**.

Threshold selection should balance detection coverage and false-positive rates according to operational requirements.

---

## 🧪 Model Verification

```bash
python verify.py
```

Expected successful output:

```text
All verification checks passed.
```

---

## 🔄 Model Retraining

The original dataset must be available locally before retraining.

```bash
python prepare_data.py
python train_v2.py
python verify.py
```

The data preparation process generates:

```text
cache/features.parquet
```

The current model was trained using approximately 15 million stratified network flows.

Retraining using the complete 39.6 million network flows requires additional computational and memory resources.

---

## 🔒 Label Leakage Prevention

Columns 64–82 in the original `allFlows.csv` dataset contain explicit attack labels.

These columns were excluded from model training to prevent direct label leakage.

Additional feature selection decisions are documented in the Model Card.

---

## ⚠️ Model Limitations

- The model operates on network flows rather than packet payloads.
- Rare attack classes require careful evaluation.
- Detection performance depends on the operating threshold.
- Temporal and cross-network generalization remain limited.
- Attack scores must not be interpreted as calibrated probabilities.
- Model predictions require validation before operational deployment.

---

## 📚 Additional Documentation

- [Scientific Model Card](MODEL_CARD.md)
- [Evaluation Metrics](metrics.json)
- [Detection Thresholds](thresholds.json)
- [Feature Schema](feature_schema.json)
- [Raw Input Schema](raw_input_schema.json)
- [Attack Class Map](class_map.json)
- [Main Project Documentation](../README.md)

---

## 👨‍💻 Developer

**Mohammed Ameen Saleh AlBareda**
- **GitHub:** [mohammed-albareda](https://github.com/mohammed-albareda)
- **LinkedIn:** [Mohammed
  Al-Bareda](https://www.linkedin.com/in/Mohammed-Albareda)
- **Email:** <mohmmedas2004@gmail.com>
- **Phone / WhatsApp:** [+967 775 503 801](tel:+967775503801)
- **Location:** Sana’a, Yemen
Cybersecurity Student | SOC Analyst Trainee | Published Researcher
