```mermaid
flowchart LR
    A[Client] --> B[FrontDoor] --> C[API Manager] 
C ----> D[Product]
C ----> E[Inventory]
C ----> F[Location]
C ----> G[Content]
C ----> H[Search]
C ----> I[Lead]

B <--> Z[[WAF Policy]]
C <--> Y[[Routes]]
C <--> X[[Authentication]]
C <--> W[[Caching]]

