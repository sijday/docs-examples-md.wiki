```mermaid
flowchart LR
    A[Client] --> B[FrontDoor] --> C[WebApp]
B <--> D[[WAF Policy]]


