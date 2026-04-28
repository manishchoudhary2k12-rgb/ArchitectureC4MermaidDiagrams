```mermaid
flowchart TD
    A[Mobile App] -->|Web Request| B(API Gateway)
    B --> C{Authentication}
    C -->|Authorized| D[(Database)]
    C -->|Denied| E[Error 403]