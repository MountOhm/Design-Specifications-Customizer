```mermaid
graph LR
    %% Custom Styling definitions to optimize contrast and visibility
    classDef datasource fill:#b3e5fc,stroke:#0288d1,stroke-width:2px,color:#01579b;
    classDef preproc fill:#e1bee7,stroke:#7b1fa2,stroke-width:2px,color:#4a148c;
    classDef baseline fill:#ffe0b2,stroke:#f57c00,stroke-width:2px,color:#e65100;
    classDef advanced fill:#d1c4e9,stroke:#512da8,stroke-width:2px,color:#311b92;
    classDef finalmodel fill:#c8e6c9,stroke:#388e3c,stroke-width:3px,color:#1b5e20;

    %% Root/Data split node
    Root["Ames Housing Unified Data"] --> Split["70/15/15 Split"]:::datasource

    %% Parallel Stream 1: Numeric Baselines (V0 -> V1 -> V1.1.1)
    Split --> Stream1["Numeric Path"]:::preproc
    Stream1 --> V0["V0: Raw Numeric Baseline"]:::baseline
    Stream1 --> V1["V1: High-Corr Numeric [r >= 0.40]"]:::baseline
    Stream1 --> V111["V1.1.1: Top 6 Numeric [r >= 0.60]"]:::baseline

    %% Parallel Stream 2: Categorical Baseline (V1.2)
    Split --> Stream2["ANOVA Path"]:::preproc
    Stream2 --> V12["V1.2: Top 5 Categorical ANOVA"]:::baseline

    %% Parallel Stream 3: Robust Preprocessing Linear (V2.1 Hybrid)
    Split --> Stream3["Hybrid Preprocessor"]:::preproc
    Stream3 --> V21["V2.1 Hybrid: All Numeric & Categorical"]:::advanced

    %% Parallel Stream 4: Collinearity Removal (V2.2 & V3 PCA)
    Split --> Stream4["Collinearity Handling"]:::preproc
    Stream4 --> V22["V2.2: Redundancy Dropped"]:::advanced
    Stream4 --> V3["V3: PCA [26 Comp. 95% Var]"]:::advanced

    %% Parallel Stream 5: Tree Ensembles & Non-Linearity (V4)
    Split --> Stream5["Non-Linear Path"]:::preproc
    Stream5 --> V4["V4: Random Forest"]:::advanced

    %% Stream Blending/Ensembling (V5)
    V21 -->|"20% Weight"| V5[["V5 Blender Ensemble"]]:::finalmodel
    V4 -->|"80% Weight"| V5

    %% Interactive Sandbox Sandbox
    V5 --> Sandbox["Interactive UI Predictor"]:::finalmodel
```
