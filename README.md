# Medi-Scribe-Sage: Clinical EHR Voice Transcription & Grounded RAG Platform

[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?style=flat-square&logo=typescript)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/Frontend-React%20%7C%20Vite-61DAFB?style=flat-square&logo=react)](https://react.dev/)
[![Whisper AI](https://img.shields.io/badge/Audio-OpenAI%20Whisper-teal?style=flat-square)](https://openai.com/research/whisper)
[![FHIR Standard](https://img.shields.io/badge/Interoperability-HL7%20FHIR-firebrick?style=flat-square)](https://hl7.org/fhir/)
[![License: MIT](https://img.shields.io/badge/License-MIT-emerald?style=flat-square)](LICENSE)

An enterprise clinical transcription and diagnostic documentation engine. Ingests raw doctor-patient ambient audio consultations, performs high-fidelity acoustic speech-to-text conversion, extracts structured SOAP clinical notes (Subjective, Objective, Assessment, Plan), and maps findings directly to standardized ICD-10-CM diagnostic codes.

---

## Clinical Architecture

```mermaid
flowchart TD
    A[Ambient Doctor-Patient Consultation Audio] --> B[Whisper Multi-Lingual Speech-to-Text]
    B --> C[Medical Entity & Pharmacology Extraction]
    C --> D[SOAP Note Generator: Subjective, Objective, Assessment, Plan]
    D --> E[ICD-10-CM & CPT Code Mapping]
    D --> F[Clinical RAG: PubMed & Drug Interaction Verifier]
    E & F --> G[FHIR Electronic Health Record JSON Export]
```

---

## Core Capabilities & Clinical Modules

| Capability | Technical Mechanism | Clinical Value |
|:---|:---|:---|
| **Ambient Speech Transcription** | OpenAI Whisper fine-tuned on clinical medical lexicons | Zero keyboard friction during patient examinations |
| **SOAP Note Synthesis** | Structured prompt engineering with clinical entity extraction | Standardized medical summaries ready for physician sign-off |
| **ICD-10-CM Auto-Coding** | Semantic embeddings matched to WHO ICD-10 diagnostic trees | Reduces billing rejection and documentation latency |
| **Contraindication Screener** | RAG retrieval against pharmacology drug-drug interaction databases | Warns against dangerous co-prescriptions |

---

## Technical Specifications

- **Frontend**: React 18, Vite, Tailwind CSS, Lucide Icons, Radix UI primitives.
- **Backend Services**: Supabase PostgreSQL, Edge Functions, Vector pgvector database for medical embedding search.
- **Compliance Alignment**: HIPAA-compliant payload encryption, strict audit logging, zero data persistence on public inference servers.

---

## Local Setup & Reproduction

```bash
git clone https://github.com/sohailahmed-bsrh/medi-scribe-sage.git
cd medi-scribe-sage
npm install
npm run dev
```
---

## Author & Engineering Profile

<div align="center">
  <img src="https://avatars.githubusercontent.com/u/359389843?v=4" width="115" height="115" style="border-radius: 50%; border: 3px solid #0D9488;" alt="Sohail Ahmed"/>
  <br/>
  <h3>Sohail Ahmed</h3>
  <p><strong>AI Engineer | Machine Learning Specialist | Full-Stack AI Developer</strong></p>
  <p>Specialized in autonomous multi-agent systems, multimodal generative AI, enterprise CRM platforms, and full-stack model deployment.</p>

  <p>
    <a href="https://github.com/sohailahmed-bsrh" target="_blank">
      <img src="https://img.shields.io/badge/GitHub-sohailahmed--bsrh-181717?style=flat-square&logo=github" alt="GitHub"/>
    </a>
    <a href="https://sohailahmed-bsrh.github.io/myportfolio/" target="_blank">
      <img src="https://img.shields.io/badge/Portfolio-Live%20Website-0284C7?style=flat-square&logo=google-chrome&logoColor=white" alt="Portfolio"/>
    </a>
    <a href="https://wa.me/923295619719" target="_blank">
      <img src="https://img.shields.io/badge/WhatsApp-%2B92%20329%205619719-25D366?style=flat-square&logo=whatsapp" alt="WhatsApp"/>
    </a>
    <a href="mailto:bsrh.tech@gmail.com">
      <img src="https://img.shields.io/badge/Email-bsrh.tech%40gmail.com-EA4335?style=flat-square&logo=gmail" alt="Email"/>
    </a>
  </p>

  <p>
    <em>Open for collaborative engineering, advanced ML/DL initiatives, and technical leadership roles worldwide.</em>
  </p>
</div>

---

### License
This repository is licensed under the [MIT License](LICENSE) - free for academic, enterprise benchmarking, and commercial deployment.
