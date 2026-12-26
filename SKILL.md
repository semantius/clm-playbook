---
name: clm-playbook
description: >-
  Build a free Contract Lifecycle Management (CLM) module on Semantius. Use
  for requests to build a CLM, contract management, contract renewal or
  contract approval system, in any wording. Typical entities: Contract,
  Counterparty, Department, Contract Template, Contract Approval, Contract
  Signer, Counterparty Contact, Approval Rule, Contract Amendment, Contract
  Renewal, Contract Request, Contract Version. Agent-first system of record:
  entities, relationships, roles, permissions, rules and business logic, from
  a data model driven by metadata.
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

- Contract repository. Entities: Contract, Counterparty, Department. Enums:
  Contract Type.
- Contract templates. Entities: Contract Template. Enums: Contract Type.

**Common:**

- Contract approvals. Entities: Contract Approval.
- Contract signing. Entities: Contract Signer, Counterparty Contact.
- Approval rules. Entities: Approval Rule, Contract Approval, Department.
  Enums: Contract Type.
- Contract amendments. Entities: Contract Amendment.
- Contract renewals. Entities: Contract Renewal.
- Contract requests. Entities: Contract Request, Department. Enums: Contract
  Type.
- Counterparty contacts. Entities: Counterparty Contact.
- Draft versions. Entities: Contract Version.

**Also available:**

- Contract key dates. Entities: Contract Key Date.
- Related contracts. Entities: Contract Relationship.
- Contract tags. Entities: Contract Tag.
- Approval chains. Entities: Approval Rule, Approval Rule Step, Contract
  Approval, Department.
- Clause library. Entities: Clause. Enums: Clause Category.
- Own legal entities. Entities: Legal Entity.
- Request questions by contract type. Entities: Request Answer, Request
  Question, Contract Request.
- Clause tracking per contract. Entities: Contract Clause. Enums: Clause
  Category.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Contract team. Entities: Contract Team Member.
- Contract obligations. Entities: Contract Obligation.
- Counterparty compliance documents. Entities: Compliance Document.
- Contract line items. Entities: Contract Line Item.
- Contract termination. Entities: Contract Termination.
- Contracts with several parties. Entities: Contract Party.
- Fallback clauses. Entities: Clause, Fallback Clause.
- Negotiation playbooks. Entities: Negotiation Playbook, Playbook
  Position.
- Payment schedule. Entities: Contract Payment.
- Signing authority. Entities: Signing Authority.
- Templates built from clauses. Entities: Clause, Contract Template,
  Template Clause.
- Contract notices. Entities: Contract Notice, Counterparty Contact.
- Contract risks. Entities: Contract Risk.
- Recurring obligations. Entities: Contract Obligation, Obligation
  Occurrence.
- Related counterparties. Entities: Counterparty Relationship.
- Retention rules. Entities: Retention Rule.
- Service levels. Entities: Service Level, Service Level Result.
- Legal holds. Entities: Legal Hold, Legal Hold Contract.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Electronic Signature
- Customer Relationship Management
- Procurement (Department, Legal Entity)
- Accounting and Billing (Department, Legal Entity)
- Third-Party Risk Management
- Legal Matter Management
- Online Terms Acceptance

Similar products: Concord, Ironclad, Juro, LinkSquares, SpotDraft, Agiloft,
Docusign CLM, ContractSafe.

**Notes (modeling facts the build applies):**

- Counterparty has a field for its kind, such as customer, supplier or
  partner.
- Contract keeps the final signed document and the date it was signed
  (electronic signature law).
- Contract records the date until which it must be kept (tax, health
  privacy, federal contractor and sanctions rules).
- Contract records whether it must be preserved for a lawsuit (federal
  litigation rules).
- Contract records whether personal or health data is shared under it and
  whether the required privacy terms are in it (California and health
  privacy law).
- Contract records whether it must be filed as a material contract
  (securities law).
- Counterparty records the date and result of its last sanctions check
  (sanctions rules).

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
   Contract team, Contract obligations, Counterparty compliance documents,
   Contract line items, Contract termination and 13 more. Just ask if you
   want to see the full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Contract approvals, Contract
   signing, Approval rules, Contract amendments, Contract renewals, Contract
   requests, Counterparty contacts, Draft versions), and apply any feature
   choices already named in the request. Also available features (Contract
   key dates, Related contracts, Contract tags, Approval chains, Clause
   library, Own legal entities, Request questions by contract type, Clause
   tracking per contract) are included only when the request or
   questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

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
