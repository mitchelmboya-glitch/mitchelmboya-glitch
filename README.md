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

**HAKI** is a digital justice application developed by YOLARA to connect people navigating the criminal justice system with legal assistance and to strengthen how advocates manage and prepare cases.

Available at [haki.yolara.org](https://haki.yolara.org), the application responds to a practical problem: accessing legal assistance often comes with costs that people living on low incomes cannot easily afford. A person may lack transport fare to reach an advocate's office, while someone living outside Nairobi faces additional distance and travel expenses. For a casual worker, taking a day away from work means losing income needed for food and other family essentials.

HAKI also responds to the challenges faced by small legal-aid teams, which often lack the staff, time, financial resources and dedicated research capacity needed to manage document-intensive cases. Lengthy case files, evidence organisation, legal research and repeated prison visits place considerable demands on already stretched teams. HAKI brings digital access and structured case-management workflows together to help people reach legal assistance and equip advocates to use their limited resources more effectively.

### Extending HAKI into Prisons: Custodial Kiosk Feasibility

YOLARA is also exploring how **HAKI custodial kiosks** extend the same digital legal-assistance application into prison environments.

The feasibility work at **Nairobi Industrial Area Remand Prison** examines how a secure, controlled access point could allow people in custody to interact with HAKI, submit legal-assistance requests and share relevant case documents without depending on personal devices or unrestricted internet access.

The technical feasibility work includes:

- A managed Windows 11 Pro kiosk environment.
- A touchscreen interface with a locked-down browser.
- Controlled document scanning and secure document submission.
- A local **.NET 8 Scanner Bridge service** that connects the kiosk to the document scanner and manages controlled document capture.
- Session isolation, inactivity handling and secure session termination.
- Confidentiality, accessibility, connectivity and institutional requirements.

The kiosk concept connects directly to HAKI's existing digital platform and case-management workflows. It is not a separate application; it is an additional access point designed for the realities of custodial environments.

This work remains at the feasibility and institutional-engagement stage. It is focused on understanding the technical, operational and institutional requirements for extending digital legal assistance into custodial settings.

### AI-Powered Legal Intelligence

Alongside the digital application and custodial access work, HAKI is developing an AI-powered legal intelligence capability to help advocates manage and analyse document-intensive criminal cases. The system uses one GPT-powered Legal Intelligence Engine to carry out five specialised analytical functions through a coordinated sequence of controlled tasks. This preserves the depth of specialist analysis without requiring five separate AI agents.

### HAKI's GPT-Powered Legal Intelligence Engine

AI processing begins only after an advocate has reviewed the matter, authorised detailed processing and approved the privacy-protected material. The advocate remains responsible for legal judgment, interpretation and decisions throughout the workflow.

#### Advocate Review and Privacy Approval

When a person submits a legal-assistance request and uploads documents, HAKI securely stores the original documents unchanged. An advocate first reviews the request and original material, assesses the matter and determines whether it should proceed to detailed AI-assisted case processing.

Once the advocate authorises detailed processing, HAKI extracts text from digital documents and uses OCR to read scanned pages. This makes the contents searchable and machine-readable while preserving references to the source documents and pages.

A dedicated server-side privacy pipeline identifies personal and sensitive information in the extracted text and replaces it with consistent, case-specific pseudonymous references. The relationship between each reference and the real identity is stored separately in a protected server-side vault. HAKI validates the pseudonymised material and presents it to the advocate, who checks the replacements and any remaining contextual clues, corrects issues and explicitly approves the material for AI processing. If validation or advocate approval is incomplete, external AI processing does not proceed.

The GPT-powered Legal Intelligence Engine receives the approved pseudonymised text and controlled document and page references needed to ground its analysis. It does not receive the identity-mapping vault. The original records remain the authoritative evidence and are available to the advocate through HAKI's controlled access and source-reference workflow.

#### Five Specialised Analytical Functions

The Legal Intelligence Engine performs five distinct functions through separate, coordinated processing tasks. The same underlying GPT model works across these tasks, using structured outputs and the relevant case context:

1. **Document Intelligence** — classifies documents, identifies their purpose and structure, organises relevant information, and locates important passages in the extracted, pseudonymised text.
2. **Evidence Analysis** — examines evidence, its relevance and its relationship to the issues in the case, while identifying evidentiary gaps and matters requiring further examination.
3. **Chronology and Contradiction Analysis** — constructs the case timeline and identifies inconsistencies, gaps, conflicting accounts and events requiring clarification.
4. **Kenyan Legal Research** — researches relevant Kenyan legislation, case law and legal principles using appropriate legal sources, with references for the advocate to inspect.
5. **Adversarial Review** — critically examines the developing case analysis, tests arguments, identifies weaknesses and alternative interpretations, and highlights issues requiring further investigation.

The **AI Intelligence Orchestrator** coordinates the sequence of tasks, manages the structured outputs and carries relevant findings between analytical stages. Independent Verification and Quality Control processes check source references, quotations, dates, legal citations and completeness. Findings are linked back to the original records through controlled source references. A separate, permission-controlled server-side service reconstructs identities before the authorised advocate reviews the results in the Evidence Ledger and workspace.

##### One GPT Engine. Five Specialised Functions. One Advocate-Led Workflow.

The five functions provide distinct forms of analysis without requiring five independent AI agents. The advocate establishes the legal context, authorises processing, approves the pseudonymised material and evaluates the resulting analysis. GPT assists with document understanding, evidence analysis, chronology, legal research and adversarial review; it does not replace professional judgment.

Pseudonyms protect identities during AI processing. Authorised advocates work with the original case records and controlled source references, not pseudonym-only reports.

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
