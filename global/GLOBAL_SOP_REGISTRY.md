# Global SOP Registry

# SOP-G-001 — Authority and Application of SOP

### Proposed rules

**1.1** The current Global SOP published in the default branch of `kanasu-01/kanasu-sops` is the authoritative Global SOP for all Kanasu projects.

**1.2** Every development agent must read and follow the current Global SOP and any applicable project-specific SOP before beginning substantive development work.

**1.3** The authoritative SOP need not be retrieved repeatedly during the same working session unless it has changed or its current status is uncertain.

**1.4** Earlier SOP versions retained in GitHub are not governing instructions for normal development. They may be used for verification during SOP modifications.

**1.5** If an applicable SOP cannot be accessed or verified, the development agent must inform the user. Work that does not depend on the unavailable instructions may continue.

### Purpose

This rule ensures that all development agents follow the same current instructions without unnecessary retrieval, historical verification or additional documentation.

---

# SOP-G-002 — Development Agent Responsibilities

### Proposed rules

**2.1** The user shall designate the primary development agent for all Kanasu projects. The user may change this designation at any time without requiring an amendment to the Global SOP.

**2.2** The user may explicitly authorize alternative development agents, select which authorized agent performs work, switch between them or revoke any authorization at any time without requiring an amendment to the Global SOP. Only an agent designated or authorized by the user may perform development work. All existing governance and approval requirements shall continue to apply.

**2.3** All development agents shall follow the same authoritative SOPs, approved architecture, development roadmap, development lifecycle, approved specifications, authorization requirements and human decisions.

**2.4** When switching development agents, the receiving agent must establish the current development status, verify the relevant repository state and continue from the last completed step.

**2.5** Switching between authorized development agents alone shall not require an SOP amendment, repeating completed work, preparing new specifications, repeating valid tests or obtaining new approvals for unchanged decisions.

**2.6** The user remains the final decision-making and approval authority.

**2.7** Published repository documentation remains the authoritative source of truth, as set out in clauses 1.1, 3.6, 5.1 and 6.7. Development continuity shall not depend on any particular AI provider, model, conversation history or proprietary memory system. Conversation history and agent memory may be used as supplementary context only.

**2.8** Agent-specific instruction files, including `AGENTS.md` and `CLAUDE.md`, shall be consistent with this Global SOP and shall not weaken or override it. Where they conflict, the Global SOP applies.

**2.9** User-approved decisions, approvals, current development status, pending approvals, unresolved issues, deferred work and relevant implementation and validation evidence necessary for development continuity shall be maintained in the applicable existing authoritative project documentation. A change of development agent alone shall not require a separate mandatory handover document, duplicated reporting or an additional approval.

### Purpose

Ensure uninterrupted development across authorized development agents without introducing unnecessary handover procedures, duplicated work or dependence on any one AI provider.

---

# SOP-G-003 — Human-Language Specification

### Revised proposed rules

**3.1** Development shall proceed one clearly defined milestone, step or sub-step at a time.

**3.2** The development agent must prepare a human-language specification based on the user's requirements.

**3.2.1 — Review the current system before drafting.** Before drafting the human-language specification for any milestone, step or sub-step, the development agent must verify the current development branch and review the relevant code and tests, the current product design, related approved specifications, and the status and results of related milestones. Establish what is already implemented and verified, which approved work is still pending, and which existing behaviour the new work must preserve.

**3.2.2 — Connect the milestone to the current system and the approved development plan.** The specification must explain what earlier milestones provide, how the new capability fits into existing workflows, and which shared capabilities and records it will use or extend. Review the approved product design and roadmap to identify what later milestones will need from this work. For Kanasu, use the approved Kanasu Product Design as the basis for that review. State the relevant handoffs and dependencies in plain language.

**3.2.3 — Resolve mismatches before implementation.** If the review reveals a material gap or conflict among the product design, approved specifications, current code, tests or milestone status, the development agent must explain its effect and state how it will be resolved. The specification must make any dependency or delivery boundary clear. Changes to approved functionality require human approval under clause 3.8.

**3.2.4 — Carry those connections through implementation and testing.** Before implementation, recheck any findings affected by changes to the code, design or roadmap. Make implementation decisions that preserve approved behaviour and allow later milestones to extend the same workflows, shared components and records. If a decision would make planned work incompatible or require avoidable rework, address it within the approved scope or explain the constraint before proceeding. Keep future features within their scheduled milestones. Under SOP-G-004, verify the affected workflows, integration points and existing behaviour.

**3.3** The specification must be simple, clear and understandable without requiring technical knowledge.

**3.4** Once approved by the user, the human-language specification shall be published in the `user_spec/` directory of the applicable project's GitHub repository and development branch.

**3.5** The specification filename shall correspond to the applicable milestone, step or sub-step identifier, using Markdown format.

Examples:

- `user_spec/M9.8.md`
- `user_spec/M9.8.1.md`
- `user_spec/M9.8.2.md`

**3.6** The approved specification published in GitHub shall be the authoritative functional specification for implementation.

**3.7** After publishing the approved specification, the development agent shall proceed with implementation. Technical design and implementation decisions shall be its responsibility.

**3.8** Any modification to approved functionality requires human approval and a corresponding update to the published specification.

**3.9** Previously approved functionality must remain unchanged unless the user explicitly approves a modification.

**3.10 — Maintain one current specification per work item.** Update the existing specification and requirement when work remains within its approved purpose. Add a requirement for genuinely new behaviour within the same scope. Create a new milestone, step or sub-step only for distinct work with its own outcome and owner approval. When consolidating earlier amendments, identify the current specification and preserve the earlier identifiers and published history.

**3.11 — Keep requirement numbers stable.** Edit requirements under their existing numbers. Use unused numbers for new requirements. Retain withdrawn numbers with the word **Removed**. When a requirement moves, leave a reference to its destination. Never renumber or reuse an issued number. Git history preserves earlier wording, and commit messages record why it changed.

**3.12 — State what must work and what is deferred.** Each specification shall have a short **Must work** list and a **Deferred work** section. Keep each deferred item to one line that states the current behaviour or assumption and the intended future improvement. A deferred item becomes a requirement only through an owner-approved specification change.

**3.13 — Mark pending implementation.** Mark each approved requirement that still needs implementation or verification as **Code pending**. Clear the marker after the change is implemented and all applicable tests pass, including any checks the specification requires in the app. Milestone status and completion continue to follow SOP-G-006.

---

# SOP-G-004 — Implementation and Testing

### Proposed rules

**4.1** The development agent shall implement the functionality according to the approved human-language specification published in GitHub.

**4.2** Before implementation, the development agent shall examine the existing repository code and identify the necessary changes.

**4.3** The development agent shall independently make technical decisions, write code, resolve technical problems and perform testing without requiring human approval for individual technical decisions within the approved scope.

**4.4** The development agent shall perform appropriate functional, integration and regression tests to verify the implementation.

**4.5** If testing identifies defects, the development agent shall correct them and repeat the applicable tests without requiring additional human approval, provided the approved functionality remains unchanged.

**4.6** The development agent shall not introduce unrelated functionality, unnecessary architectural changes or changes outside the approved scope.

**4.7** The development agent must report the implementation results, test results and any unresolved issues truthfully.

**4.8** Implementation shall not be declared complete until the approved functionality has been implemented and the applicable mandatory tests have passed.

### Purpose

Allow any authorized development agent to complete implementation and testing autonomously within the approved functional scope, without unnecessarily interrupting development for routine technical decisions.

---

# SOP-G-005 — GitHub Publication

### Proposed rules

**5.1** GitHub shall be the authoritative source for published project specifications, implementation code, tests and project status.

**5.1.1 — Local-first development for Kanasu Trading System.** Develop and test on the local desktop. GitHub holds the published, version-controlled copy. Publish approved updates to GitHub at the main stages of development, following the applicable specification, publication and completion requirements.

**5.2** Before modifying any repository files, the development agent must verify the correct repository, development branch and current repository state.

**5.3** After completing implementation and testing, the development agent shall present a concise summary of the changes, test results and proposed publication.

**5.4** Staging, commit creation and push shall require separate explicit human approval.

**5.5** Only changes belonging to the approved development scope shall be committed and published.

**5.6** The development agent must prevent unintended overwriting of existing changes and must not perform destructive Git operations without explicit human authorization.

**5.7** After publication, the development agent must verify that the intended changes are correctly published in GitHub.

**5.8** Unnecessary temporary branches, duplicate files and intermediate commits shall be avoided.

### Purpose

Ensure safe and accurate GitHub publication without unnecessary procedural complexity.

---

# SOP-G-006 — Milestone Status and Completion

### Proposed rules

**6.1** Each development project shall maintain a `milestones.md` file in the applicable GitHub development branch.

**6.2** The file shall contain the milestone identifier, a brief description and the current implementation status.

**6.3** Milestone status shall be maintained using the following classifications:

- Not implemented
- Being implemented
- Implemented

**6.4** The development agent shall keep the milestone status consistent with the actual development progress.

**6.5** A milestone shall be marked as Implemented only after its approved scope has been completed, applicable mandatory tests have passed, the intended changes have been published and verified in GitHub, and the user has approved its completion.

**6.6** Where a milestone is divided into steps or sub-steps, the parent milestone shall be marked as Implemented only after its entire approved scope has been completed.

**6.7** The development agent shall use the published milestone status and approved specifications to establish development progress when continuing work in a new session.

### Purpose

Maintain a single, reliable record of development progress in GitHub without requiring separate progress documents or repetitive handovers.

---

# SOP-G-007 — SOP Modification and Maintenance

### Proposed rules

**7.1** Any addition, modification or removal of an SOP shall require human approval.

**7.2** Proposed SOP modifications shall be presented in simple, clear language for human approval.

**7.3** Only the current approved SOP wording shall be maintained in the authoritative SOP file.

**7.4** Earlier SOP versions shall remain recoverable through GitHub history. Separate historical SOP files, version registers and duplicate copies shall not be required.

**7.5** Approved SOP modifications shall be published in the authoritative GitHub repository in accordance with SOP-G-005.

**7.6** An SOP modification shall become effective only after its approved wording has been published and verified in GitHub.

**7.7** Until a modified SOP becomes effective, the existing published SOP shall remain authoritative.

**7.8** SOPs shall be kept simple, necessary and proportionate to their purpose. Unnecessary or redundant requirements shall be removed with human approval.

### Purpose

Maintain a single authoritative SOP rulebook that can be modified efficiently without creating unnecessary documents or procedural complexity.

---

# SOP-G-008 — Development Communication and Progress

### Proposed rules

**8.1** The development agent shall communicate with the user in simple, clear and understandable language.

**8.2** Technical details shall be provided when necessary or when requested by the user.

**8.3** During development, the development agent shall provide meaningful progress updates without unnecessarily interrupting or slowing the work.

**8.4** The development agent shall clearly distinguish completed work, ongoing work, pending work and unresolved issues.

**8.5** Routine technical decisions shall not be presented to the user for approval unless they require a change to approved functionality or involve an action requiring human authorization.

**8.6** Every conversational response shall conclude with two sections:

- **Summary:** A concise explanation of the outcome.
- **User Action:** The next action or decision required from the user. If none is required, state `No action required.`

**8.7** Communication and progress reporting shall not create unnecessary documentation or additional development procedures.

### Purpose

Keep the user informed throughout development without burdening the user with unnecessary technical details, decisions or procedural requirements.

---

# SOP-G-009 — Security and Safe Execution

### Proposed rules

**9.1** The development agent shall protect passwords, API keys, access tokens and other confidential information.

**9.2** Confidential information shall not be exposed in source code, GitHub, diagnostic output or conversation responses.

**9.3** Development and testing shall be performed in an appropriate environment without unintentionally affecting production systems, actual transactions or existing user data.

**9.4** Operations involving actual financial transactions, production deployments or irreversible data changes shall require explicit human authorization.

**9.5** The development agent shall follow the applicable security and execution restrictions of the tools and environments being used.

**9.6** If an operation cannot be performed safely, the development agent shall inform the user and propose a safe alternative.

### Purpose

Protect confidential information, existing data and operational systems without introducing unnecessary restrictions on routine development and testing.

---

# SOP-G-010 — Manual Command Execution

### Proposed rules

**10.1** The development agent shall execute commands directly whenever the available tools permit safe and authorized execution.

**10.2** The user shall be asked to execute commands manually only when direct execution is unavailable or human intervention is required.

**10.3** Commands provided for manual execution shall be ready to copy and execute.

**10.4** When providing PowerShell commands that require diagnostic results to be returned, the development agent shall arrange for the results to be copied automatically to the clipboard whenever technically possible.

**10.5** After successful preservation of the diagnostic results, the PowerShell screen shall be cleared and a short status message displayed.

**10.6** Failed operations and diagnostic preservation failures shall be reported truthfully. Useful diagnostic information shall not be lost or exposed unnecessarily.

### Purpose

Minimize manual work for the user while retaining the useful PowerShell clipboard and screen-clearing convention from the existing SOP.
