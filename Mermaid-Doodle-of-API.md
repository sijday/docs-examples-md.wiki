```mermaid
flowchart LR
    A["Client"] --> B(("FrontDoor"))
    B --> C{"API Manager"}
    C ----> D["Product"] & E["Inventory"] & F["Location"] & G["Content"] & H["Search"] & I["Lead"]
    D <--> K{{"KeyVault"}} & S{{"Storage"}} & L{{"Function App"}} & ASP{{"App Service Plan"}} & MI{{"Managed Identity"}} & T{{"Private Endpoints"}} & R{{"Private Runner"}}
    B <--> Z[["WAF Policy"]] & V[["Custom Policy"]] & TLS[["TLS Certificate"]]
    C <--> Y[["Routes"]] & X[["Authentication"]] & W[["Caching"]]

     T:::todo
     R:::todo
     X:::todo
     W:::todo
    classDef todo fill:red
    linkStyle 0 stroke:#00C853,fill:none
    linkStyle 1 stroke:#00C853,fill:none
    linkStyle 2 stroke:#00C853,fill:none
    linkStyle 3 stroke:#00C853,fill:none
    linkStyle 4 stroke:#00C853,fill:none
    linkStyle 5 stroke:#00C853,fill:none
    linkStyle 6 stroke:#00C853,fill:none
    linkStyle 7 stroke:#00C853
```