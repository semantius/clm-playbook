---
name: clm-playbook
description: >-
  Build a free Contract Lifecycle Management (CLM) module on Semantius. Also
  use for requests to build contract management, contract renewal or contract
  approval systems, in any wording. Typical entities: Contracts,
  Counterparties, Departments, Contract Approvals, Contract Templates,
  Contract Signers, Counterparty Contacts, Contract Renewals, Contract
  Amendments, Contract Versions, Contract Requests, Contract Obligations,
  Approval Rules. Agent-first system of record: entities, relationships,
  roles, permissions, rules and business logic, from a data model driven by
  metadata.
---

# CLM Playbook

Build a Contract Lifecycle Management (CLM) module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Contract repository. Keep every contract in one place with its
  counterparty, type, department, owner, dates, value and status. Entities:
  Contracts, Counterparties, Departments. Enums: Contract Type, Counterparty
  Type.
- Contract approvals. Ask the right people for approval before signature and
  keep each decision with its date. Entities: Contract Approvals.
- Contract templates. Keep the approved standard contracts and start new
  contracts from them. Entities: Contract Templates. Enums: Contract Type.
- Contract signing. Record who signs for each side, in which order, and when
  each one signed. Entities: Contract Signers, Counterparties, Counterparty
  Contacts.

**Common:**

- Contract renewals. Prepare and record the decision to renew, renegotiate
  or let a contract end, before its notice deadline. Entities: Contract
  Renewals. Enums: Renewal Type.
- Contract amendments. Record every agreed change to a signed contract, with
  its date and what it changes. Entities: Contract Amendments.
- Contract versions. Keep each draft that goes back and forth in
  negotiation, with who sent it, when, and what changed. Entities: Contract
  Versions.
- Contract requests. Let colleagues ask for a contract with the facts
  needed, and sort and assign the requests. Entities: Contract Requests,
  Counterparties, Departments. Enums: Contract Type.
- Contract obligations. List what each side must do under a contract, who is
  responsible and by when, and check it off. Entities: Contract Obligations.
  Enums: Obligation Type.
- Approval rules. Set once who must approve which contracts, by type, value
  or department. Entities: Approval Rules, Contract Approvals, Departments.
  Enums: Contract Type.

**Also available:**

- Clause library. Keep approved wording for single clauses to reuse in any
  contract. Entities: Clauses. Enums: Clause Category.
- Legal entities. Record which of the organization's own companies is the
  party to each contract. Entities: Legal Entities.
- Contract relationships. Link contracts with each other and say how, such
  as order under a master agreement, replacement or supporting document.
  Entities: Contract Relationships. Enums: Relationship Type.
- Contract clauses. Record what a contract says on important points, such as
  liability, data protection or notice, and where it differs from the
  standard. Entities: Contract Clauses. Enums: Clause Category.
- Contract key dates. Follow any number of dates per contract beyond start,
  end and notice, such as a price increase, an option or the end of
  confidentiality, each with a responsible person. Entities: Contract Key
  Dates.
- Insurance certificates. Collect the insurance certificates, tax forms and
  similar proofs a contract asks for, and watch when they expire. Entities:
  Insurance Certificates, Counterparties. Enums: Compliance Document Type.
- Contract tags. Put free labels on contracts to group and find them.
  Entities: Contract Tags, Tagged Contracts.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Contract teams. Entities: Contract Team Members.
- Signing authorities. Entities: Signing Authorities.
- Contract terminations. Entities: Contract Terminations.
- Contract line items. Entities: Contract Line Items.
- Contract parties. Entities: Contract Parties, Counterparties.
- Template questions. Entities: Contract Templates, Template Questions.
- Contract risks. Entities: Contract Risks.
- Negotiation playbook. Entities: Playbook Positions.
- Payment schedules. Entities: Scheduled Payments.
- Recurring obligations. Entities: Contract Obligations, Obligation Due
  Dates.
- Playbook review. Entities: Playbook Positions, Review Findings.
- Request forms. Entities: Contract Requests, Request Answers, Request
  Questions.
- Retention rules. Entities: Retention Rules.
- Contract notices. Entities: Contract Notices.
- Fallback clauses. Entities: Clauses, Fallback Clauses.
- Request routing rules. Entities: Contract Requests, Departments, Request
  Routing Rules.
- Template clauses. Entities: Clauses, Contract Templates, Template
  Clauses.
- Approval delegation. Entities: Approval Delegations, Contract Approvals.
- Contract payments. Entities: Contract Payments.
- Service level tracking. Entities: Service Level Results, Service Levels.
- Negotiation issues. Entities: Negotiation Issues.
- Online agreements. Entities: Online Acceptances, Online Agreements.
- Contract disputes. Entities: Contract Disputes.
- Counterparty relationships. Entities: Counterparty Relationships.
- Legal holds. Entities: Held Contracts, Legal Holds.
- Playbooks per contract type. Entities: Contract Playbooks, Playbook
  Positions.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Customer Relationship Management (Counterparties)
- Procurement (Counterparties, Departments, Legal Entities)
- Vendor Risk Management (Counterparties)
- Accounting (Counterparties, Departments, Legal Entities)
- Legal Matter Management

Similar products: Concord, Ironclad, LinkSquares, Juro, Agiloft,
ContractSafe, SpotDraft, Docusign CLM.

**Notes (modeling facts the build applies):**

- Counterparty Contacts hold everyone at the counterparty who negotiates,
  signs or receives notices, not only the signers.
- Contracts hold the signed document as a file (ESIGN Act).

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- Electronic signature (Contract Signers, Contracts): Send the contract to
  an electronic signature service and bring back the signed document and
  signing dates.
- Contract documents from templates (Contract Templates, Contracts): Fill
  a template with the contract's data and produce the finished document.
- Contract data extraction (Contracts, Counterparties): Read an uploaded
  contract with AI and fill in its parties, dates, value and terms.
- Document editing and redlining (Contract Versions): Edit and compare
  contract text with tracked changes in an online editor or in Microsoft
  Word, and save it as a version.
- CRM exchange (Contract Requests, Contracts, Counterparties): Take
  customer and deal facts from the CRM and send contract status and dates
  back.
- Automatic renewal and expiration (Contract Renewals, Contracts): Move an
  automatically renewing contract into its next term on the renewal date
  when nobody gave notice.
- Text search in scanned contracts (Contracts): Turn scanned contracts
  into text so that a search finds words inside them.
- AI review against the playbook (Contract Versions, Playbook Positions):
  Compare the other side's document with the negotiation positions and
  suggest changes.
- Contract requests from email or chat (Contract Requests): Take requests
  and approval decisions from a team chat tool.
- Cloud storage connection (Contracts): Copy contract files to or from a
  cloud storage service such as Google Drive or SharePoint.
- Questions answered from contract text (Contracts): Answer a question in
  plain words by reading the contract files and show where the answer comes
  from.
- Purchasing or accounting connection (Contracts, Counterparties):
  Exchange suppliers and contract terms with the purchasing or accounting
  system.
- Calendar connection (Contracts): Put expiration and notice dates into
  people's own calendars.
- Bulk contract sending (Contract Templates): Create and send one template
  to many recipients from a spreadsheet.
- HR system connection for offer letters (Contract Templates, Contracts):
  Take candidate data from the recruiting system and create the offer letter
  from it.
- Website acceptance capture (Online Acceptances, Online Agreements): Show
  online terms on a website and record each acceptance.

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `clm` ("Contract Lifecycle Management") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Contract teams, Signing authorities, Contract terminations, Contract line
   items, Contract parties and 21 more. Just ask if you want to see the full
   list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Contract renewals, Contract
   amendments, Contract versions, Contract requests, Contract obligations,
   Approval rules), and apply any feature choices already named in the
   request. Also available features (Clause library, Legal entities,
   Contract relationships, Contract clauses, Contract key dates, Insurance
   certificates, Contract tags) are included only when the request or
   questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features, each with what it does and the entities it
   holds, say "We recommend including all of these" and ask whether the user
   wants them all. The reply is "all", "none" or the features the user
   wants. After the answer, list the also available features the same way,
   without a recommendation, and ask "Do you want any of these too?" The
   reply is "none", "all" or the features the user wants. With one feature
   in a list, ask in the singular. An included feature brings all its
   entities and enums. A feature that is not included brings none of them.
   An entity that an included feature also has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Contract Lifecycle Management" with slug `clm`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.

   Before that response, write `clm-automations-requirements.md` with the
   implementation notes whose entities are all in the module now, in the
   folder you work in, or hand it to the user as a file when there is none.
   Leave out every note with an entity that was not built. For each one:
   what has to happen, the entities it works with, how the work is done by
   hand until then, and what is to be decided (the tool, the connection, how
   often). Set nothing up and ask nothing. When no note is left, write no
   file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
