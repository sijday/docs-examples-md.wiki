```mermaid
flowchart LR
    A[Client] --> B((FrontDoor)) --> C[Static WebApp]

B <--> Z[[WAF Policy]] & V[[Custom Policy]] & TLS[[TLS Certificate]]

C <--> PR{{Private Runner}} & PE{{Private Endpoint}}

    classDef todo fill:red
    PR:::todo


