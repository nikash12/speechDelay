flowchart TD
    A[Audio Input<br/>Children's Speech 2-8 yrs] --> B[Preprocessing]
    
    B --> B1[Noise<br/>Reduction]
    B --> B2[Signal<br/>Enhancement] 
    B --> B3[Normalization]
    
    B1 --> C[Feature Extraction]
    B2 --> C
    B3 --> C
    
    C --> C1[MFCC]
    C --> C2[Spectral]
    C --> C3[Prosodic]
    
    C1 --> D[ML Models]
    C2 --> D
    C3 --> D
    
    D --> D1[CNN]
    D --> D2[SVM]
    D --> D3[Random<br/>Forest]
    
    D1 --> E[Ensemble<br/>Decision]
    D2 --> E
    D3 --> E
    
    E --> F[Risk<br/>Assessment]
    F --> G[Output]
    
    G --> G1[Risk<br/>Score]
    G --> G2[Classification]
    G --> G3[Recommendations]
    
    style A fill:#e3f2fd,color:#000000
    style B fill:#fff3e0,color:#000000
    style C fill:#f3e5f5,color:#000000
    style D fill:#ffebee,color:#000000
    style E fill:#e8f5e8,color:#000000
    style F fill:#fff8e1,color:#000000
    style G fill:#e0f2f1,color:#000000
    style G1 fill:#c8e6c9,color:#000000
    style G2 fill:#c8e6c9,color:#000000
    style G3 fill:#c8e6c9,color:#000000
    style B1 fill:#fff3e0,color:#000000
    style B2 fill:#fff3e0,color:#000000
    style B3 fill:#fff3e0,color:#000000
    style C1 fill:#f3e5f5,color:#000000
    style C2 fill:#f3e5f5,color:#000000
    style C3 fill:#f3e5f5,color:#000000
    style D1 fill:#ffebee,color:#000000
    style D2 fill:#ffebee,color:#000000
    style D3 fill:#ffebee,color:#000000
