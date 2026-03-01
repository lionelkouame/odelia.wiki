sequenceDiagram
    autonumber
    participant ERP as ERP / Logiciel Comptable
    box rgb(245, 245, 245) Middleware Open Source (Hexagonal)
    participant Core as Core Métier (Domain)
    participant Adapt as Adaptateurs (Ports)
    end
    participant PPF as Portail Public (Fiscal)
    participant SAE as Coffre-Fort (Archive)

    Note over ERP, SAE: Processus de Facturation et Archivage

    ERP->>Core: 1. Envoi facture brute (JSON/CSV)
    
    rect rgb(230, 240, 255)
    Note over Core: Traitement Interne
    Core->>Core: 2. Validation & Calcul Hash (SHA-256)
    Core->>Adapt: 3. Mapping vers Factur-X / UBL
    end

    rect rgb(255, 245, 230)
    Note over Adapt, PPF: Flux Fiscal (Obligatoire)
    Adapt->>PPF: 4. Transmission Facture (API)
    PPF-->>Adapt: 5. Accusé de Réception (Status: Reçu)
    end

    rect rgb(230, 255, 230)
    Note over Adapt, SAE: Flux Légal (Approche API First)
    Adapt->>SAE: 6. Ordre d'archivage (Doc + Preuve PPF + Hash)
    SAE-->>Adapt: 7. Ticket d'archivage (Preuve de dépôt)
    end

    Adapt-->>Core: 8. Consolidation des métadonnées
    Core-->>ERP: 9. Statut Final: "Archivée & Transmise"