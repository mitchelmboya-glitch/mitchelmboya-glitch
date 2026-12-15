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

## HAKI's Six-Agent, Two-Stage AI Architecture

HAKI uses six specialised AI agents across two distinct stages of legal assistance. The first agent conducts preliminary case assessment, producing an initial case summary and advocate brief from the information and documents submitted. The remaining five agents undertake detailed case intelligence and analysis during full case processing.

### Stage 1 — AI-Powered Preliminary Case Assessment: One Agent

When a person submits an authorised legal-assistance request and uploads documents, HAKI securely stores the original documents and begins document extraction, OCR and privacy preparation.

The **Case Intake and Assessment Agent** is the first of HAKI's six AI agents. It conducts an initial assessment of the matter, helping establish its nature, subject matter, procedural position, urgency and immediate legal concerns.

The agent analyses the submitted information and prepares an evidence-linked preliminary case summary and advocate brief. The brief identifies the parties, allegations or charges, procedural history, important dates, urgent issues, available evidence, missing information and questions requiring clarification. Each factual statement links back to the relevant uploaded document, page or passage.

Before external AI processing, HAKI applies task-scoped pseudonymisation to sensitive information. Identifying details are replaced with pseudonymous references, while the original documents remain unchanged and the identity mapping is held separately in a protected server-side vault. Privacy validation takes place before the pseudonymised material proceeds to external AI processing. A separate authorised server-side process reconstructs identities after processing, so the advocate receives the preliminary brief with actual names and identities rather than pseudonyms.

The preliminary assessment provides the advocate with an organised understanding of the matter, its urgency and the issues requiring attention. It supports initial legal evaluation, identification of immediate procedural concerns and determination of the appropriate next steps.

### Stage 2 — Full AI Case Processing: Five Agents

Following the initial assessment and acceptance of representation, HAKI moves into detailed case intelligence. The advocate initiates this stage through the dedicated **Full Case Processing** control in the advocate workspace.

HAKI prepares case-scoped pseudonymisation and presents a privacy review. The advocate checks and approves or corrects the proposed pseudonymisation before external AI analytical processing begins.

Five specialised AI agents then work on the approved pseudonymised case material:

1. **Document Intelligence Agent** — examines case documents and extracts relevant information.
2. **Evidence Analyst Agent** — analyses the evidence, its relevance and its relationship to the issues in the case.
3. **Chronology and Contradiction Agent** — builds the case timeline and identifies inconsistencies, gaps and conflicting accounts.
4. **Kenyan Legal Research Agent** — researches relevant Kenyan legislation, case law and legal principles.
5. **Adversarial Review Agent** — critically examines the developing case analysis, identifying weaknesses, alternative interpretations and issues requiring further investigation.

The **AI Intelligence Orchestrator** coordinates the five agents and their tasks. Independent Verification and Quality Control processes check source references, quotations, dates, legal citations and completeness. After those checks, HAKI automatically reconstructs identities before the findings reach the advocate-facing Evidence Ledger and workspace.

### Six Agents. Two Stages. One Connected Legal Intelligence Workflow.

The first agent conducts preliminary case assessment, giving the advocate an organised summary and brief of the matter. The other five undertake detailed case intelligence after representation has been accepted.

**The first agent establishes an understanding of the matter. The other five deepen that understanding through full case analysis.**

Pseudonyms protect identities during AI processing. Advocates work with real names and identities, not pseudonym-only reports.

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
