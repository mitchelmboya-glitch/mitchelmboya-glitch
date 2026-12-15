# Mitchel Mboya

**Founder & CEO | Digital Justice Innovation | Public-Interest Technology**

I am a Kenyan advocate and public-interest technology builder working at the intersection of **access to justice, responsible AI and privacy-preserving infrastructure**.

Through **YOLARA (Young Offenders Legal Aid and Reform Advocacy)**, I lead the development of technology that responds to practical barriers in the justice system and strengthens the capacity of advocates serving people navigating criminal proceedings.

## Why this work matters

For many people, getting legal assistance is not simply a matter of finding an advocate. A trip to a legal-aid office comes with transport costs. For someone living outside Nairobi, distance adds another burden. For a casual worker, taking a day away from work means losing the wages the family relies on for food and other essentials. In insecure work, absence also carries the risk of being replaced.

Seeking legal assistance must never become another source of financial vulnerability.

The organisations trying to provide that assistance face their own constraints. Grassroots legal-aid teams work with limited budgets, small teams and heavy caseloads. Prison visits consume travel time and resources. Lengthy documents and legal research require careful attention, often without dedicated research capacity.

My work with YOLARA responds to both sides of this challenge: making legal assistance easier to reach and equipping advocates with better tools to serve the people who rely on them.

## Current work: HAKI by YOLARA

**HAKI** is an integrated digital justice platform connecting people seeking legal assistance with advocates and secure case-management workflows. Its digital legal-assistance and case-management platform is operational. Custodial access and advocate-facing legal intelligence are active development workstreams.

The platform brings together three connected capabilities:

1. **Digital access to legal assistance** — registration, legal-assistance requests, case intake, document submission and advocate workflows.
2. **Custodial access infrastructure** — YOLARA has started exploring how HAKI kiosks extend the same digital legal-assistance service into prisons and correctional facilities. Feasibility testing has started at Nairobi Industrial Area Remand Prison.
3. **Legal intelligence and trust infrastructure** — privacy-preserving document and evidence analysis, source traceability, controlled identity reconstruction and advocate oversight.

These are connected parts of one justice infrastructure: helping people reach legal assistance, extending that access into custodial settings and strengthening the work of advocates.

## HAKI's two-stage intelligence architecture

HAKI separates preliminary understanding of a potential matter from full case intelligence after an advocate accepts representation.

### Stage 1 — Preliminary Case Assessment

When a person submits an authorised legal-assistance request and uploads documents, HAKI securely stores the originals and begins trusted extraction, OCR and privacy preparation.

The **Case Intake and Assessment Agent** prepares an evidence-linked brief explaining what the matter is about: parties, allegations, procedural history, important dates, urgent issues, missing information and questions requiring clarification. Every factual statement links to the uploaded document and page or passage.

Sensitive information is protected before external AI processing. The preliminary assessment uses task-scoped pseudonymised content that has passed privacy validation. A separate protected server-side service reconstructs identities before the brief reaches the advocate. The advocate sees actual names and identities, not pseudonyms.

The advocate reviews the brief and decides whether to accept representation, request further information, decline or refer the matter. Urgent issues are surfaced immediately.

### Stage 2 — Full Case Processing

After accepting representation, the advocate initiates detailed analysis through a dedicated **Full Case Processing** control in the advocate workspace.

HAKI prepares case-scoped pseudonymisation and presents a privacy review. The advocate checks and approves or corrects the proposed pseudonymisation before external analytical processing begins.

Five specialised agents then analyse the approved pseudonymised material:
1. Document Intelligence Agent.
2. Evidence Analyst Agent.
3. Chronology and Contradiction Agent.
4. Kenyan Legal Research Agent.
5. Adversarial Review Agent.

The Intelligence Orchestrator coordinates their work. Independent Verification and Quality Control check source references, quotations, dates, legal citations and completeness. After those checks, HAKI automatically reconstructs identities before findings reach the advocate-facing Evidence Ledger and workspace.

**Pseudonyms protect identities during AI processing. Advocates work with real names and identities, not pseudonym-only reports.**

## Privacy-preserving AI and professional accountability

Legal documents carry deeply personal information about people's liberty, families and circumstances. HAKI's architecture separates original records, trusted extraction, identifier detection, case-scoped pseudonymisation, analytical processing and the protected identity-mapping vault.

Analytical agents and external model providers never access the mapping vault. Identity reconstruction takes place through a separate, permission-controlled server-side service before findings reach an authorised advocate.

Pseudonymisation reduces exposure; it does not equal anonymisation. Contextual re-identification risk, source traceability, least-privilege access and human review remain central design requirements.

Advocates retain responsibility for legal interpretation, advice, strategy and decisions. AI does not decide guilt, innocence, bail, sentencing, detention or other matters affecting liberty or legal rights.

## Building for real-world justice environments

HAKI responds to practical barriers faced by people seeking legal assistance and by grassroots legal-aid organisations. Digital access reduces avoidable journeys. Custodial kiosk feasibility work explores a controlled route for people without personal devices or unrestricted internet. Legal intelligence extends the capacity of small advocate teams handling document-intensive matters.

The kiosk work remains at feasibility and institutional-engagement stage. AI legal-intelligence capabilities remain in development. The public project documentation distinguishes operational platform functions from work under development.

## Technical interests

- Responsible AI and human-centred system design
- Privacy engineering, pseudonymisation and controlled identity reconstruction
- Evidence-grounded legal intelligence and source traceability
- Digital justice and public-interest infrastructure
- Data protection, digital rights and technology governance
- Secure systems for resource-constrained and restricted environments
- Translating legal and institutional requirements into working technology

## Selected public work

- [HAKI project repository](https://github.com/yolara254/haki-project)
- [HAKI reference architecture](https://github.com/yolara254/haki-project/blob/main/docs/HAKI-REFERENCE-ARCHITECTURE.md)
- [Public-interest technology thesis](https://github.com/yolara254/haki-project/blob/main/docs/PUBLIC-INTEREST-TECHNOLOGY-THESIS.md)
- [Privacy-preserving AI](https://github.com/yolara254/haki-project/blob/main/docs/PRIVACY-PRESERVING-AI.md)
- [Agent specifications](https://github.com/yolara254/haki-project/blob/main/docs/agents/AGENT-SPECIFICATIONS.md)
- [Platform status](https://github.com/yolara254/haki-project/blob/main/docs/PLATFORM-STATUS.md)

## About

I build practical, rights-respecting technology that responds to structural barriers, not simply digitised versions of existing processes. My work is grounded in legal practice, public-interest innovation and the belief that access to justice depends on people having meaningful ways to exercise their rights.

**YOLARA:** [yolara.org](https://www.yolara.org)  
**HAKI:** [haki.yolara.org](https://haki.yolara.org)

**Location:** Kenya
