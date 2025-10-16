Slussen

Flödesdiagram
```mermaid
sankey-beta
Nyhetsbrevet,Slussen,200
Expobesokare,Slussen,10
Expoutstallare,Slussen,30
```

Och ett diagram


```mermaid
 graph TD
    %% Define the main components (Nodes)

    subgraph Slussen_Mamma [Slussen 1.0 Legacy System]
        W_M[Web App: Slussen 1.0]
        M[DB: slussen Mamma]
        WJM[WebJob: sendmail Invitations]
    end
    class W_M,M,WJM legacy-node

    subgraph SlussenMVC_2_0 [Slussen 2.0 Code-First]
        A[API Nyheter, Kalender, Orgs]
        D[DB: slussenMobile]
        WJ_CM[WebJob: Skapa mail]
        WJ_SM[WebJob: Skicka mail]
        WJ_Sync[WebJob: Synka data fran Mamma]
        WJ_SG[WebJob: Hamta mailinfo fran SendGrid]
        WJ_SI[WebJob: searchIndexer]
    end
    class A,D,WJ_CM,WJ_SM,WJ_Sync,WJ_SG,WJ_SI modern-node

    SG((External Service: SendGrid)) 
    U[User / Client]
    class SG,U external-node

    %% Define the flow and relationships (Edges)

    %% User Access
    U -->|Uses| W_M
    U -->|Uses| A

    %% Slussen 1.0 (Web App & Data)
    W_M -->|Reads/Writes| M

    %% Data Flow / Sync
    M -->|Data Sync| WJ_Sync
    WJ_Sync -->|Writes Data To| D

    %% Mail Flow (Legacy)
    M --> WJM
    WJM -->|Sends Mail| SG

    %% Mail Flow (Slussen 2.0)
    D --> WJ_CM
    WJ_CM --> WJ_SM
    WJ_SM -->|Sends Mail| SG
    SG -->|Mail Status/Info| WJ_SG
    WJ_SG -->|Updates Status In| D

    %% API and Data Access (API uses 2.0)
    A -->|Reads/Writes| D

    %% Indexing
    D --> WJ_SI

    %% --- Styling ---
    classDef legacy-node fill:#FFF8DC, stroke:#D2B48C, stroke-width:2px, color:#654321;
    classDef modern-node fill:#E0FFFF, stroke:#87CEEB, stroke-width:2px, color:#2F4F4F;
    classDef external-node fill:#F0F8FF, stroke:#ADD8E6, stroke-width:2px, color:#4682B4;
```
