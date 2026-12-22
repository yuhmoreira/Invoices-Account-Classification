# Pipeline

```mermaid
flowchart TD
    A[Original invoices<br>343 items] --> C[Extended dataset<br>5,000 items, source marked]
    B[Spreadsheet of<br>accounting rules] --> C
    C --> D[Training<br>3,551 items]
    C --> E[Four test groups<br>1,449 items]
    D --> F[Compare text features<br>with grouped cross-validation]
    F --> G[Logistic regression<br>on character patterns]
    D --> H[Choose confidence cut-off<br>for 97% accuracy]
    G --> I{Is it a tool?}
    I -- yes --> J[Capitalization limit<br>decides: BRL 1,300 per unit]
    I -- no --> K[Keep suggested account]
    J --> L{Confidence at or<br>above the cut-off?}
    K --> L
    H --> L
    E --> L
    L -- yes --> M[Post automatically]
    L -- no --> N[Send to review]
```
