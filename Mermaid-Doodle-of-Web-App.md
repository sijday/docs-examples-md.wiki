```mermaid
flowchart LR
    A[Client] --> B((FrontDoor)) --> C[Static WebApp]

B <--> Z[[WAF Policy]] & V[[Custom Policy]] & TLS[[TLS Certificate]]

C <--> PR{{Private Runner Deployment}} & PE{{Private Endpoint}}

    classDef todo fill:red
    classDef dev fill:green
    classDef sbx fill:yellow
    PR:::todo
    B:::dev
    C:::dev
    PE:::dev
    TLS:::dev
    Z:::dev


