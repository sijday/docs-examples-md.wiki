```mermaid
flowchart LR
    A["Client"] --> B(("FrontDoor"))
    B --> C{"API Manager"}
    C ----> D["Product"] & E["Inventory"] & F["Location"] & G["Content"] & H["Search"] & I["Lead"]
    D <--> K{{"KeyVault"}} & S{{"Storage"}} & L{{"Function App"}} & ASP{{"App Service Plan"}} & MI{{"Managed Identity"}} & T{{"Private Endpoints"}} & R{{"Private Runner"}}
    B <--> Z[["WAF Policy"]] & V[["Custom Policy"]] & TLS[["TLS Certificate"]]
    C <--> Y[["Policy"]] & X[["Authentication"]] & W[["Caching"]]
    D & E -----> SBCU(Service Bus Customer) 
    D & E ----- SBCO(Service Bus Construction)
    SBCU ---> SBCUPE(Private Endpoint)
    SBCO ---> SBCOPE(Private Endpoint)

     T:::todo
     R:::todo
     X:::todo
     Y:::todo
     W:::todo
     SBCOPE:::todo
     SBCUPE:::todo
     B:::dev
     C:::dev
     D:::sbx
     E:::sbx
     F:::sbx
     G:::sbx
     H:::sbx
     I:::sbx
     K:::sbx
     L:::sbx
     S:::sbx
     Z:::dev
     TLS:::dev
     SBCU:::sbx
     SBCO:::sbx
     ASP:::sbx
     MI:::sbx
    classDef todo fill:red
    classDef dev fill:green
    classDef sbx fill:yellow
    linkStyle 0 stroke:#00C853,fill:none
    linkStyle 1 stroke:#00C853,fill:none
    linkStyle 2 stroke:#00C853,fill:none
    linkStyle 3 stroke:#00C853,fill:none
    linkStyle 4 stroke:#00C853,fill:none
    linkStyle 5 stroke:#00C853,fill:none
    linkStyle 6 stroke:#00C853,fill:none
    linkStyle 7 stroke:#00C853
```