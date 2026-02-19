# PACU Nurse Diagnose + Plan

程序化 PACU 护理诊断和计划的决策工具。

## 白板笔记整理

### 系统评估框架（Assessment by System）

| System | 评估项 |
|--------|--------|
| **CNS** | LOC, GCS, pupils, pain (meds?), tight in chest, change in demeanour |
| **CVS** (Perfusion) | HR, BP, cap refill, temp, colour, SR?, PLVC, 12-lead ECG |
| **RESP** | RR, SpO2, chest auscultation, WoB, use of accessory muscles, crackles, coughing (productive/wet) |
| **Renal** | U/O, BGL |
| **GIT** | Fasting, NTv (nausea/vomiting) |
| **Integ** (Integumentary) | wound, drain, dressing |
| **Plan** | based on findings above |

### 关键参数正常范围

- pH: 7.35 - 7.45
- PaCO2: 35 - 45
- FiO2: target based on condition
- Blood gases, Hb

### Case Study: Mr Smith（35M）

**Initial obs:** SpO2 93%, HR 64, RR 20, BP 110/80, Temp 36.0

**Progression & Decision Points:**
- SpO2 下降 + worsening →
  - ? Pain → ? medication
  - ? Blood loss → ? further investigation → ? IV fluids
  - ? Sepsis
  - ? Aspiration → empty IV bags, suction
- SpO2 继续变化 → check GCS, ECG + consider intubation
- HR 升到 130, BP 140/95
- 给 HFNP (High Flow Nasal Prong) → SpO2 95%, HR 120
- 后续 SpO2 93, RR 20

### Chain of Survival

Early Recognition → Early CPR → Early Defib

### Primary Survey（< 30 seconds）

D → R → S → A → B → C → D
- D: Danger
- R: Response
- S: Send for help / Scream
- A: Airway
- B: Breathing
- C: CPR
- D: Defib

### Secondary Survey (ABCD)

| Step | 评估项 |
|------|--------|
| **A** (Airway) | Patency, ? obstruction → chin lift, O2 |
| **B** (Breathing) | RR, rise & fall, SpO2, WoB?, auscultation, CO2, nasal |
| **C** (Circulation) | Hemodynamics |
| **D** (Disability) | GCS, pupils, BGL, IV obs |

Then: Diagnosis → Chest X-ray → Drugs

## Decision Tree 思路

```
Patient arrives in PACU
    │
    ▼
System Assessment (CNS → CVS → RESP → Renal → GIT → Integ)
    │
    ▼
Abnormal findings?
    │
    ├─ SpO2 < 95% ──→ RESP pathway
    │   ├─ ? Pain → analgesics
    │   ├─ ? Blood loss → IV fluids, notify surgeon
    │   ├─ ? Sepsis → cultures, antibiotics
    │   ├─ ? Aspiration → suction, positioning
    │   └─ ? Airway obstruction → jaw thrust, O2, consider intubation
    │
    ├─ HR abnormal ──→ CVS pathway
    │   ├─ Tachycardia → fluid status? pain? bleeding?
    │   └─ Bradycardia → meds? vagal?
    │
    ├─ BP abnormal ──→ CVS pathway
    │   ├─ Hypotension → bleeding? sepsis? anaphylaxis?
    │   └─ Hypertension → pain? anxiety? pre-existing?
    │
    ├─ GCS changed ──→ CNS pathway
    │
    └─ All within normal → routine monitoring + plan for discharge
```

## Scrub Scout - Lapa Chole 待改

- [ ] ACORN standard: 三个sharp dish on table
- [ ] 加complication: insufflator导致的shoulder pain（CO2膈肌刺激→referred pain）

## TODO

- [ ] 和妈咪确认框架是否正确
- [ ] 补充每个pathway的具体nursing interventions
- [ ] 确定输出格式（app? web tool? flowchart?）
- [ ] 加入更多case studies练习
