# CareSync Patient Monitor | LabVIEW

CareSync is a LabVIEW coursework simulation that turns five manually entered vital signs into per-measurement indicators, a prioritized overall status, an event log, and five trend charts. Group 15 exercised the design in LabVIEW Community 2026 Q3.

## Monitoring cycle

```mermaid
flowchart TD
    A["Start monitoring"] --> B["Read five simulated vital signs"]
    B --> C["Compare measurements with configured limits"]
    C --> D["Resolve overall status and explanation"]
    C --> E["Update per-vital warning indicators"]
    D --> F["Log status or explanation changes"]
    B --> G["Update five trend charts"]
    E --> H["Wait 250 ms"]
    F --> H
    G --> H
    H --> I{"Stop requested?"}
    I -->|No| B
    I -->|Yes| J["IDLE"]
```

## Status priority

```mermaid
flowchart LR
    A{"Monitoring active?"} -->|No| B["IDLE"]
    A -->|Yes| C{"SpO₂ below 90%?"}
    C -->|Yes| D["CRITICAL"]
    C -->|No| E{"Any warning flag?"}
    E -->|Yes| F["WARNING"]
    E -->|No| G["NORMAL"]
```

| Simulated measurement | Inclusive normal band |
| --- | --- |
| Heart rate | 60–100 BPM |
| Body temperature | 36.1–37.2 °C |
| Oxygen saturation | 95–100% |
| Systolic pressure | 90–120 mmHg |
| Diastolic pressure | 60–80 mmHg |

The front panel displays current status and its explanation, individual warning lights, and one chart per vital sign. Chart history reflects manually entered values. All limits are educational simulation settings.

## Manual verification

The group report records eight cases that matched expectations, including normal readings, warning and critical conditions, and inclusive lower and upper boundaries. One draft case expected NORMAL but returned WARNING because 36.0 °C and 90% SpO₂ both fall below their normal bands. [Review the full test matrix](docs/manual-test-cases.md).

**Project:** SEC-186 LabVIEW Programming, Group 15 · B. Babitha Reddy, Challa Sriya and Taruni Meda.
