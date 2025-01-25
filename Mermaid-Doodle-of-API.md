```mermaid
flowchart LR
    A[Client] --> B((FrontDoor)) --> C((API Manager)) 
C ----> D[Product]
D <--> K[KeyVault]
D <--> S[Storage]
D <--> L[Function App]
D <--> P[App Service Plan]
D <--> T[Private Endpoint]
D <--> R[Private Runner]

C ----> E[Inventory]
C ----> F[Location]
C ----> G[Content]
C ----> H[Search]
C ----> I[Lead]

B <--> Z[[WAF Policy]]
B <--> V[[Custom Policy]]
C <--> Y[[Routes]]
C <--> X[[Authentication]]
C <--> W[[Caching]]

