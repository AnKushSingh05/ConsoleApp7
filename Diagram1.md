```mermaid
graph TD
     A["Start"] --> B["Input Data"]
    B --> C{"Valid?"}
    C -->|Yes| D["Process"]
    C -->|No| E["Show Error"]
    D --> F["Save Result"]
    E --> B
    F --> G["End"]
```     