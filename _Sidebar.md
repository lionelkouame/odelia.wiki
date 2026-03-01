# 🔄 The 4 Critical Stages of Electronic Invoicing

This document outlines the technical and functional flow of an invoice within our middleware, following the **Hexagonal Architecture** pattern.

---

## 1. Acquisition & Data Normalization (Input)
*The entry point of the Hexagon.*

* **Data Reception:** The middleware receives raw data (JSON/CSV) from an ERP via the **Symfony/API Platform** layer.
* **Business Validation:** * Verification of mandatory fiscal fields (VAT numbers, legal mentions).
    * Arithmetic consistency (Net + VAT = Gross).
* **Semantic Mapping:** Data is mapped to our internal **Domain Model** (POPO - Plain Old PHP Objects) to ensure independence from external formats.

---

## 2. The "Hybrid" Forge (Factur-X / ZUGFeRD)
*Generating the legal document.*

* **XML Generation:** Data is exported into a structured format: **UBL 2.1** or **CII** (Cross Industry Invoice).
* **PDF/A-3 Generation:** A long-term archival PDF is created for human readability.
* **Embedding:** The XML file is attached *inside* the PDF. This creates a "Hybrid" file that is both human-readable and machine-readable.



---

## 3. Electronic Sealing & Signing (Security)
*Ensuring integrity and authenticity.*

* **Digital Signature:** Application of a server-side certificate (eIDAS / RGS** compliant).
* **Formats:** **PAdES** (PDF Advanced Electronic Signature) or **XAdES** (XML).
* **Performance Note:** While initially handled by PHP, this stage is designed to be offloaded to the **Rust Worker** for high-performance cryptographic operations.

---

## 4. Transmission & Lifecycle Management (Output)
*Interacting with the external ecosystem.*

* **Routing:** Secure transmission to the **National Tax Portal (PPF)** or a **Certified Service Provider (PDP)**.
* **Status Tracking:** The middleware monitors the invoice lifecycle via Webhooks/API polling:
    * `SUBMITTED`: Sent to the portal.
    * `RECEIVED`: Acknowledged by the recipient's platform.
    * `REJECTED`: Refused due to format or business error.
    * `PAID`: Payment status reported for tax accounting.



---

## 🛠️ Architecture Mapping
| Stage | Component | Tech Stack |
| :--- | :--- | :--- |
| **1. Input** | Primary Adapter | Symfony / API Platform |
| **2. Forge** | Secondary Adapter | PHP (Current) ➡️ Rust (Future) |
| **3. Signing** | Secondary Adapter | Rust (High Performance) |
| **4. Routing** | Infrastructure Layer | Symfony HttpClient / Messenger |