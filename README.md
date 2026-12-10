```mermaid
flowchart LR
    %% Styling
    classDef data fill:#e1f5fe,stroke:#039be5,stroke-width:2px,color:#01579b;
    classDef process fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px,color:#4a148c;
    classDef model fill:#e8f5e9,stroke:#43a047,stroke-width:2px,color:#1b5e20;
    classDef ensemble fill:#fff3e0,stroke:#fb8c00,stroke-width:3px,color:#e65100;

    A[Unified Ames Dataset] --> B[70/15/15 Data Split] --> C{EDA & Profiling}
    
    C -->|Numeric Correlation| D1[Linear Models V0 - V1.1.1]
    C -->|ANOVA Ranking| D2[Categorical Model V1.2]
    C -->|KDE Missingness Analysis| D3[Hybrid Model V2.1]
    C -->|Collinearity Removal / PCA| D4[Linear V2.2 & PCA V3]
    C -->|Non-Linear Mapping| D5[Random Forest V4]

    D3 -->|20% Weight| E[Weighted Blender Model V5]
    D5 -->|80% Weight| E
    
    E --> F[Holdout Test Set Evaluation]

    %% Apply Styles
    class A,B data;
    class C process;
    class D1,D2,D3,D4,D5 model;
    class E,F ensemble;
```
