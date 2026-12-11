# Manual simulation test cases

These observations come from the Group 15 project report. Each row uses manually entered values in LabVIEW Community 2026 Q3.

| Case | Heart rate (BPM) | Temp (°C) | SpO₂ (%) | BP (mmHg) | Expected | Observed |
| --- | ---: | ---: | ---: | --- | --- | --- |
| Normal | 72 | 36.8 | 98 | 120/80 | NORMAL | NORMAL |
| Heart rate warning | 110 | 36.8 | 98 | 120/80 | WARNING | WARNING |
| Temperature warning | 72 | 38.2 | 98 | 120/80 | WARNING | WARNING |
| SpO₂ warning | 72 | 36.8 | 92 | 120/80 | WARNING | WARNING |
| SpO₂ critical | 72 | 36.8 | 85 | 120/80 | CRITICAL | CRITICAL |
| Blood pressure warning | 72 | 36.8 | 98 | 155/95 | WARNING | WARNING |
| Draft lower boundary | 60 | 36.0 | 90 | 90/60 | NORMAL | WARNING |
| Corrected lower boundary | 60 | 36.1 | 95 | 90/60 | NORMAL | NORMAL |
| Upper boundary | 100 | 37.2 | 100 | 120/80 | NORMAL | NORMAL |

The draft test placed temperature and oxygen saturation below their configured normal ranges. The corrected test checks the inclusive lower endpoint for all five inputs.
