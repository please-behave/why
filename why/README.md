# Please Behave

Please Behave makes software development governance explicit, executable and verifiable, independently of who or what writes the code.

AI-assisted development is becoming more autonomous, while responsibility for quality, architectural consistency, maintainability and adherence to requirements stays with developers and organizations. Compilers, tests and linters already provide deterministic gates, but many expectations cannot be expressed through them alone: whether an implementation satisfies its documented requirements, whether a change respects architectural decisions, whether unnecessary complexity was introduced. Reviews by language models can evaluate these questions, but their judgments are probabilistic. Please Behave combines both in one configurable governance model and establishes whether explicitly configured expectations are satisfied, with evidence when they are not.

## Platform

The CLI verifies one repository at a time and works without the platform. The platform collects what CI and collectors report, so that an organization can see for each commit which rules passed in which version. It does not block builds; the CLI and the CI gates do.

CI and developer environments send attestations, release facts and deployment facts to the gateway, which forwards them to the ledger. A source-control collector reports repository inventory and default-branch heads to the ledger directly. The cockpit reads from the ledger only.

## Principles

- **Governance without orchestration.** Please Behave governs outcomes and not how they are produced ([DEC-0001](decisions/DEC-0001.yaml)).
- **Agent-agnostic.** It is independent of coding agents and AI providers. Executable adapters connect providers, and the product supplies none.
- **Verification as code.** Governance definitions live next to the source. They are declarative, version-controlled, human-readable and reviewable.
- **Evidential weight.** Deterministic and probabilistic verification stay distinguishable ([DEC-0002](decisions/DEC-0002.yaml)).
- **Explicit enforcement.** Quality gates prevent progression when required conditions are not satisfied. A violation is distinguished from a technical failure to verify. A locally bypassable hook is no unconditional guarantee, and verification in CI is the authoritative one.
- **Actionable and auditable results.** Results are structured and machine-readable. They state what was evaluated, the outcome, the evidence, the violations, what prevented verification and which source state was evaluated.
- **Minimal complexity.** Keep each component focused on its responsibility. Add services, storage and extension points only when the product needs them.

The [interface principles](../brand/interface-principles.md) apply to Please Behave web surfaces.

## Guiding question

Does this make development expectations easier to define, verify, enforce or understand without unnecessarily taking control of the development process? If not, it probably does not belong in Please Behave.

## Artifacts

- [DEC-0001](decisions/DEC-0001.yaml) Governance Without Orchestration
- [DEC-0002](decisions/DEC-0002.yaml) Verdicts Carry Their Evidential Weight
- [DEC-0003](decisions/DEC-0003.yaml) One Repository per Component
- [DEC-0004](decisions/DEC-0004.yaml) Rust for the CLI and Services
- [DEC-0005](decisions/DEC-0005.yaml) CLI Binary and Service Images
- [DEC-0006](decisions/DEC-0006.yaml) Component-Owned Versioned HTTP Contracts
- [DEC-0007](decisions/DEC-0007.yaml) Public Access Through a Proxy
- [DEC-0008](decisions/DEC-0008.yaml) Attestations Carry Reported Evidence
- [DEC-0009](decisions/DEC-0009.yaml) Shared Visual Identity (superseded by DEC-0028)
- [DEC-0010](decisions/DEC-0010.yaml) Stable Rule Identity
- [DEC-0011](decisions/DEC-0011.yaml) Owner-Assigned Rule Versions (superseded by DEC-0039)
- [DEC-0012](decisions/DEC-0012.yaml) Rule Version Registration (superseded by DEC-0040)
- [DEC-0013](decisions/DEC-0013.yaml) Verification Against Rule Registrations (superseded by DEC-0056)
- [DEC-0014](decisions/DEC-0014.yaml) Rule Knowledge in Registrations
- [DEC-0015](decisions/DEC-0015.yaml) Rule Registration Ownership (superseded by DEC-0057)
- [DEC-0016](decisions/DEC-0016.yaml) Rule Set Identity and Versions (superseded by DEC-0058)
- [DEC-0017](decisions/DEC-0017.yaml) Rule Set Version Registration (superseded by DEC-0041)
- [DEC-0018](decisions/DEC-0018.yaml) Rule Sets Bound in Attestations
- [DEC-0019](decisions/DEC-0019.yaml) Rule Set Compliance (superseded by DEC-0055)
- [DEC-0020](decisions/DEC-0020.yaml) Release Facts (superseded by DEC-0059)
- [DEC-0021](decisions/DEC-0021.yaml) Evidence per Commit
- [DEC-0022](decisions/DEC-0022.yaml) Deployment Targets (superseded by DEC-0060)
- [DEC-0023](decisions/DEC-0023.yaml) Deployment Facts (superseded by DEC-0061)
- [DEC-0024](decisions/DEC-0024.yaml) Repository Inventory and Status
- [DEC-0025](decisions/DEC-0025.yaml) Archived Repositories (superseded by DEC-0063)
- [DEC-0026](decisions/DEC-0026.yaml) Shared Web Interface Principles
- [DEC-0027](decisions/DEC-0027.yaml) UTC Timestamps, Local Display and Calendar Days of the Installation
- [DEC-0028](decisions/DEC-0028.yaml) Shared Visual Identity and Interface Palette
- [DEC-0029](decisions/DEC-0029.yaml) Hook-Bound Execution Points Report Like Any Attestation
- [DEC-0030](decisions/DEC-0030.yaml) API Keys Serve Agent Environments (superseded by DEC-0062)
- [DEC-0031](decisions/DEC-0031.yaml) Git-Hook Run Identifiers and Commit Links (superseded by DEC-0068)
- [DEC-0032](decisions/DEC-0032.yaml) Repository Monitoring Modes (superseded by DEC-0064)
- [DEC-0033](decisions/DEC-0033.yaml) List Archived Repositories on Request (superseded by DEC-0063)
- [DEC-0034](decisions/DEC-0034.yaml) Attestation Context and Release-Point Reporting
- [DEC-0035](decisions/DEC-0035.yaml) Rule Set Members That Do Not Apply Do Not Count (superseded by DEC-0055)
- [DEC-0036](decisions/DEC-0036.yaml) Viewer Access Derived from GitHub Collaborators (superseded by DEC-0069)
- [DEC-0037](decisions/DEC-0037.yaml) Visibility by Relationship to the Owner (superseded by DEC-0069)
- [DEC-0038](decisions/DEC-0038.yaml) One Logging Model for All Components
- [DEC-0039](decisions/DEC-0039.yaml) Owner-Assigned Rule and Rule Set Versions
- [DEC-0040](decisions/DEC-0040.yaml) Register Rule Definitions and Tracked File Digests
- [DEC-0041](decisions/DEC-0041.yaml) Register Rule Set Definitions and Member Digests
- [DEC-0042](decisions/DEC-0042.yaml) Verify Results Within Their Digest Scheme (superseded by DEC-0056)
- [DEC-0043](decisions/DEC-0043.yaml) Organization Administrators Derived from the Code Host
- [DEC-0044](decisions/DEC-0044.yaml) Governance Policies Declared in Code, Registered and Bound (superseded by DEC-0065)
- [DEC-0045](decisions/DEC-0045.yaml) Compliance Against Governance Policies (superseded by DEC-0066)
- [DEC-0046](decisions/DEC-0046.yaml) Waivers for Governance Policies
- [DEC-0047](decisions/DEC-0047.yaml) Commit Links Follow Rewrites and Travel with the Push (superseded by DEC-0068)
- [DEC-0048](decisions/DEC-0048.yaml) Reports Over Time and Their History (superseded by DEC-0067)
- [DEC-0049](decisions/DEC-0049.yaml) Announced Stages Are the Impact Preview
- [DEC-0050](decisions/DEC-0050.yaml) Only a Repository's Own Rules Block
- [DEC-0051](decisions/DEC-0051.yaml) Complete Rule Sets Need Verified Results (superseded by DEC-0055)
- [DEC-0052](decisions/DEC-0052.yaml) Reports Are Shown With Their Objects (superseded by DEC-0067)
- [DEC-0053](decisions/DEC-0053.yaml) The Latest Registered State of a Policy Applies (superseded by DEC-0065)
- [DEC-0054](decisions/DEC-0054.yaml) Policy Assignments in One File per Rule Set (superseded by DEC-0065)
- [DEC-0055](decisions/DEC-0055.yaml) When a Rule Set Is Complete (superseded by DEC-0073)
- [DEC-0056](decisions/DEC-0056.yaml) Verification of Results Against Registrations
- [DEC-0057](decisions/DEC-0057.yaml) Ownership of Registrations
- [DEC-0058](decisions/DEC-0058.yaml) Rule Set Identity and Versioning
- [DEC-0059](decisions/DEC-0059.yaml) Reported Release Facts
- [DEC-0060](decisions/DEC-0060.yaml) Registered Deployment Targets
- [DEC-0061](decisions/DEC-0061.yaml) Reported Deployment Facts
- [DEC-0062](decisions/DEC-0062.yaml) What API Keys May Submit
- [DEC-0063](decisions/DEC-0063.yaml) Archived Repositories Stay in the Inventory
- [DEC-0064](decisions/DEC-0064.yaml) Monitoring Modes of a Repository
- [DEC-0065](decisions/DEC-0065.yaml) Governance Policies Are Declared, Registered and Bound
- [DEC-0066](decisions/DEC-0066.yaml) Evaluating Repositories Against Governance Policies
- [DEC-0067](decisions/DEC-0067.yaml) Reports on Objects and Their History
- [DEC-0068](decisions/DEC-0068.yaml) Commit Links and Push Records
- [DEC-0069](decisions/DEC-0069.yaml) Viewer Access Follows the Code Host
- [DEC-0070](decisions/DEC-0070.yaml) Request IDs and Reason Codes
- [DEC-0071](decisions/DEC-0071.yaml) Policy Documents and Assignment Files
- [DEC-0072](decisions/DEC-0072.yaml) History of Status, Outcomes and Monitoring
- [DEC-0073](decisions/DEC-0073.yaml) A Rule That Nothing Triggered Counts as Passed
- [DEC-0074](decisions/DEC-0074.yaml) A Disabled Rule Counts Nowhere
- [DEC-0075](decisions/DEC-0075.yaml) The CI Run That Arrived Last Decides
- [DEC-0076](decisions/DEC-0076.yaml) The Address of the Server Stays Out of Output
- [DEC-0077](decisions/DEC-0077.yaml) Binding a Policy Across Organizations Grants No Sight
- [DEC-0078](decisions/DEC-0078.yaml) Gateway and Senders Bridge Short Outages
- [DEC-0079](decisions/DEC-0079.yaml) The Execution Point Alone Chooses the Reviews
- [DEC-0080](decisions/DEC-0080.yaml) Renamed and Deleted Repositories
- [DEC-0081](decisions/DEC-0081.yaml) Repository Identity Independent of the Name
- [DEC-0082](decisions/DEC-0082.yaml) Every Change Carries over to the Next Platform Version
- [DEC-0083](decisions/DEC-0083.yaml) Agents Read Findings Through the Cockpit
