mermaid

flowchart TD
    A[Primary Objective of Data Management] --> B{Regulatory / Risk Control?}
    B -->|Yes| C{Need Independence?}
    C -->|Yes| D[Report to CRO / Risk]
    C -->|No| E[Report to CFO]

    B -->|No| F{Operational Efficiency / Data Quality?}
    F -->|Yes| G{Mature IT Governance?}
    G -->|Yes| H[Report to CIO / IT]
    G -->|No| I[Report to COO]

    F -->|No| J{Business Value & Analytics?}
    J -->|Yes| K{Strategic Growth Lever?}
    K -->|Yes| L[Report to CDO / Business Strategy]
    K -->|No| M[Report to CFO]

    J -->|No| N{Innovation / Competitive Advantage?}
    N -->|Yes| O[Independent CDO reporting to CEO]
    N -->|No| P[Report to CIO with dotted line to CEO]