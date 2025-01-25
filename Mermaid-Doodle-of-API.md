```mermaid
flowchart LR
    A[Client] --> B((FrontDoor)) --> C{API Manager}

classDef todo fill:red

C ----> D[Product]
D <--> K{{KeyVault}}
D <--> S{{Storage}}
D <--> L{{Function App}}
D <--> ASP{{App Service Plan}}
D <--> MI{{Managed Identity}}
D <--> T{{Private Endpoints}}:::todo
D <--> R{{Private Runner}}:::todo

C ----> E[Inventory]
C ----> F[Location]
C ----> G[Content]
C ----> H[Search]
C ----> I[Lead]

B <--> Z[[WAF Policy]]
B <--> V[[Custom Policy]]
B <--> TLS[[TLS Certificate]]
C <--> Y[[Routes]]
C <--> X[[Authentication]]:::todo
C <--> W[[Caching]]:::todo

