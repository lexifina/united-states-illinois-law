# Planned Developments

mermaid
graph TD
A[Application Filing] --> B[Plans Submitted to Plan Commission]
B --> C[Schedule Plan Commission Hearing]
C --> D[Zoning Administrator Review (Recommendation)]
D --> E[Department of Planning & Development Review (Recommendation)]
E --> F[Public Hearing Notice (Published, Mailed, Posted)]
F --> G[Plan Commission Hearing (Recommendation)]
G --> H[Committee on Zoning Hearing]
H --> I[City Council Decision]

style A fill:#f9f,stroke:#333
style B fill:#f9f,stroke:#333
style C fill:#f9f,stroke:#333
style D fill:#f9f,stroke:#333
style E fill:#f9f,stroke:#333
style F fill:#f9f,stroke:#333
style G fill:#f9f,stroke:#333
style H fill:#f9f,stroke:#333
style I fill:#f9f,stroke:#333

B -->|5 days| A
C -->|7 days| B
E -->|60 days| D
```

---
