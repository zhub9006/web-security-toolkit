# Clinical Trial Case Studies in Data Privacy

## 1. NCT06489847 — SPPB++ (Stanford University)
**Automated Video-Based Health Assessment**

- **Data Type:** Video recordings of physical assessments
- **Privacy Measures:**
  - Video automatically encrypted on device
  - Secure upload to Stanford privacy-protected servers
  - No IPD sharing
- **Web Security Lesson:** End-to-end encryption for user-generated media, with zero-access server architecture.

---

## 2. NCT07590271 — AI for IBD Diagnosis (Taichung Veterans General Hospital)
**AI/NLP on Electronic Health Records**

- **Data Type:** Retrospective EHR data (4,500 patients)
- **Privacy Measures:**
  - All processing within de-identified, secure computing environment
  - Explicit data privacy and information security guarantees
  - No IPD sharing
- **Web Security Lesson:** Process sensitive data in isolated compute environments; never expose raw data to inference APIs.

---

## 3. NCT04911998 — TavieSkin mHealth App (Pierre Fabre)
**Mobile Health App with Patient-Reported Data**

- **Data Type:** Self-reported health data via mobile app
- **Privacy Measures:**
  - E-consent with detailed data privacy information
  - Data anonymized by service provider (MedClinik) before transfer to sponsor
  - GDPR compliance with defined data controller/processor roles
  - 15-year data retention with purpose limitation
  - Secure server with encrypted transfer channels
  - Patient rights: access, rectification, limitation, objection
- **Web Security Lesson:** Full GDPR-style consent + anonymization pipeline + defined data roles = gold standard for web apps handling sensitive data.

---

## 4. NCT07304908 — LLMs in Medicine (Peking University)
**Public Perception of AI Ethics & Data Leaks**

- **Data Type:** Survey data on LLM acceptance
- **Key Finding:** Ethical conflict scenario (hospital data leak from LLM testing) significantly affected public acceptance
- **Web Security Lesson:** Data breach transparency impacts user trust; build breach notification and incident response into your security posture from day one.

---

## 5. NCT07383675 — Tinnitus EHR Study (Shanghai Jiao Tong University)
**Multicenter EHR-Based Research**

- **Data Type:** De-identified EHR data from 3 hospitals (3,345 patients)
- **Privacy Measures:**
  - Direct identifiers removed
  - Privacy safeguards per institutional policies and regulations
  - No IPD sharing
- **Web Security Lesson:** Multi-tenant data systems need per-tenant de-identification pipelines and access controls.

---

## 6. NCT07095972 — CGM in Metabolic Surgery (Pennington Biomedical)
**Continuous Glucose Monitoring Data**

- **Data Type:** CGM sensor data, clinical records
- **Privacy Measures:**
  - Data privacy protocols in evaluation process
  - IPD sharing: YES — with formal request, ethical review, and data protection compliance
  - Shared data includes study protocol, SAP, ICF, CSR, and analytic code
  - Access requires scientific justification and ethical review
- **Web Security Lesson:** When data must be shared, use controlled-access frameworks with audit trails, ethical review gates, and purpose limitation.
