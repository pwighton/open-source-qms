# Electronic Signatures on Git and a Forge: Design Notes for 21 CFR Part 11

*Working design document.  Started 2026-10-22.  This is the full-detail
companion to Section 8.1 of `open-source-qms.md`; the pitch will summarise
it.  Items marked **(verify)** have not yet been checked against a primary
source.*

## 1. Purpose and Scope

The open-source QMS (see `open-source-qms.md`) uses git and a forge (GitHub,
GitLab, Gitea or Forgejo) as its document and record control system.  Its
Tier 1 and Tier 2 claims (Section 7 of the pitch) do not need electronic
signatures.  Tier 3 does: records that must carry a signature meeting 21 CFR
Part 11 currently need a separate system.

This document works out, requirement by requirement, what git plus a forge
already provides, where it falls short of Part 11, and the smallest addition
that would close each gap.  The aim is a design that:

- adds as little new machinery as possible;
- keeps signatures in git, so they survive a change of forge (Section 5.3 of
  the pitch);
- works the same way on every major forge;
- can be validated (Section 8.2 of the pitch).

### 1.1 Status Summary (2026-10-22)

| Row | Requirement | Status | Details |
|---|---|---|---|
| 1 | Identity (11.100, 11.200, 11.300) | Solved: forge accounts or keys mapped to people in a controlled signer registry; several authentication options (Section 6.5) | Sections 5.1, 6.5, 7.2 |
| 2 | Signature/record linking (11.70) | Solved for documents (signed tags on document blobs) and for issue-based records (signed snapshots committed to git at defined signature points).  Open: snapshot format and signature points per record type | Sections 5.2, 5.2.1, 6.2 |
| 3 | Meaning (11.50(a)(3)) | Solved: Approvals-table roles as meanings, inside the signed tag | Sections 5.3, 5.3.1 |
| 4 | Date and time (11.50(a)(2), 11.10(e)) | Solvable: RFC 3161 trusted timestamps.  Choices open | Section 5.4 |
| 5 | Authentication at signing (11.200, 11.300) | Solved, with several options: device keys (hardware token, built-in TPM/Secure Enclave, phone passkey), a re-authenticating server (commercial, self-hosted, or added to an open-source forge), or handwritten signatures on rendered copies.  Strongest: FIDO2 token with PIN and touch, provable from the signature | Sections 5.5, 6.5 |
| 6 | Human-readable form (11.50(b)) | Solved: signature blocks filled at render time from verified signatures | Section 5.6 |

**The design in two sentences:** the *evidence format* is fixed: each
signature is a signed git tag on the exact content of one document,
timestamped by an RFC 3161 authority, verified by CI against a controlled
signer registry, and shown in the document's Approvals table only in rendered
copies (rows 2, 3, 4 and 6).  *How the signer authenticates* (rows 1 and 5)
is a choice among several options (Section 6.5); the strongest and
server-free option is a FIDO2 hardware token requiring PIN and touch.

**Open decisions:**

- issue-based records: the snapshot format, and the signature points for
  each record type (Section 5.2.1);
- effective date: set before signing, or kept out of the file and filled at
  render time (Section 5.3.1);
- which timestamping authority, and where tokens are stored (Section 5.4);
- which authentication option(s) to support (Section 6.5); if tokens, FIDO2
  vs OpenPGP (FIDO2 recommended; Section 5.5);
- where rendered copies are published, and whether CI signs PDFs
  (Section 5.6).

Related work: DearAuditor's open-source GitHub-native eQMS implements a
working Part 11 signing ceremony; Section 6.7 audits it and compares it with
this design.

Items still to verify are collected in Section 9.

## 2. Background and Terminology

### 2.1 Git objects and hashes

Git stores everything as *objects*, each identified by a hash of its content:

- a **blob** is the content of one file at one moment;
- a **tree** is a directory listing (names and the blobs or trees they point
  to);
- a **commit** points to a tree (a snapshot of the whole repository), to its
  parent commit(s), and records an author, a committer, two dates and a
  message;
- an **annotated tag** is an object that points to any other object (usually
  a commit, but it can be a blob) and carries its own name, tagger, date and
  message.

Because each object's identity is the hash of its content, and commits
include their parents' hashes, changing anything in history changes every
hash after it.  This makes git history *tamper-evident*: changes can be made,
but not without being detectable.

Git's default hash is SHA-1 in a hardened form that detects known collision
attacks.  Git also supports SHA-256 repositories, but forge support is
limited **(verify current GitHub/GitLab/Gitea support)**.

### 2.2 The forge

A forge hosts repositories and adds features that are *not* part of git:
user accounts and authentication, pull requests (merge requests on GitLab),
reviews and approvals, issues, protected branches and tags, and CI.  These
live in the forge's own database.  This distinction matters throughout: data
in git travels with every clone; data in the forge's database does not.

### 2.3 Digital signatures

A digital signature uses a **key pair**: a *private key* that only the signer
can use, and a *public key* that anyone can use to check signatures.  Signing
some data computes a value from the data and the private key.  Anyone with
the public key can confirm two things: that the signature was made by the
holder of the private key, and that the data has not changed by a single
byte since.

Git supports signing commits (`git commit -S`) and tags (`git tag -s`) with
three kinds of key: OpenPGP (GPG), SSH, and X.509 certificates.  It verifies
them with `git verify-commit` and `git verify-tag`.  GitHub, GitLab and
Gitea can show a "Verified" badge when the public key is registered with the
user's account.

## 3. The Part 11 Requirements

Quoted from the current eCFR text of 21 CFR Part 11 (checked 2026-10-22):

- **11.10(a)** "Validation of systems to ensure accuracy, reliability,
  consistent intended performance, and the ability to discern invalid or
  altered records."
- **11.10(e)** "Use of secure, computer-generated, time-stamped audit trails
  to independently record the date and time of operator entries and actions
  that create, modify, or delete electronic records.  Record changes shall not
  obscure previously recorded information."
- **11.50(a)** Signed electronic records "shall contain information
  associated with the signing that clearly indicates all of the following:
  (1) The printed name of the signer; (2) The date and time when the signature
  was executed; and (3) The meaning (such as review, approval, responsibility,
  or authorship) associated with the signature."
- **11.50(b)** These items "shall be included as part of any human readable
  form of the electronic record (such as electronic display or printout)."
- **11.70** "Electronic signatures and handwritten signatures executed to
  electronic records shall be linked to their respective electronic records to
  ensure that the signatures cannot be excised, copied, or otherwise
  transferred to falsify an electronic record by ordinary means."
- **11.100(a)** "Each electronic signature shall be unique to one individual
  and shall not be reused by, or reassigned to, anyone else."
- **11.100(b)** The organization "shall verify the identity of the
  individual" before sanctioning their electronic signature.
- **11.100(c)** Users must certify to FDA that their electronic signatures
  "are intended to be the legally binding equivalent of traditional
  handwritten signatures."
- **11.200(a)(1)** Non-biometric signatures must "Employ at least two distinct
  identification components such as an identification code and password."
  - (i) In "a single, continuous period of controlled system access, the first
    signing shall be executed using all electronic signature components;
    subsequent signings shall be executed using at least one electronic
    signature component that is only executable by, and designed to be used
    only by, the individual."
  - (ii) Signings "not performed during a single, continuous period of
    controlled system access" must each use "all of the electronic signature
    components."
- **11.200(a)(2)** Signatures must "Be used only by their genuine owners."
- **11.200(a)(3)** They must be administered so that use by anyone other than
  the genuine owner "requires collaboration of two or more individuals."
- **11.300** Controls for identification codes and passwords "to ensure
  their security and integrity", including:
  - (a) "Maintaining the uniqueness of each combined identification code and
    password";
  - (b) "Ensuring that identification code and password issuances are
    periodically checked, recalled, or revised (e.g., to cover such events as
    password aging)";
  - (c) "loss management procedures to electronically deauthorize lost,
    stolen, missing, or otherwise potentially compromised tokens, cards, and
    other devices", and to issue replacements "using suitable, rigorous
    controls";
  - (d) "transaction safeguards to prevent unauthorized use", and to "detect
    and report in an immediate and urgent manner any attempts at their
    unauthorized use";
  - (e) "Initial and periodic testing of devices, such as tokens or cards,
    that bear or generate identification code or password information".

### 3.1 FDA Enforcement Policy (verified 2026-10-23)

Source: FDA, *Guidance for Industry: Part 11, Electronic Records; Electronic
Signatures — Scope and Application* (August 2003; FDA's guidance page lists
it as September 2003, docket FDA-2003-D-0143).  Local copy:
`refs/fda2003part11.pdf`.
Line numbers below are the guidance's own.

**Where FDA is lenient: enforcement discretion.**  During a "re-examination
of part 11", FDA does "not intend to take enforcement action to enforce
compliance with the validation, audit trail, record retention, and record
copying requirements of part 11" (lines 36 to 42):

| Area | Provision | Lines | What still applies |
|---|---|---|---|
| Validation | 11.10(a), and the matching 11.30 requirement | 216–220 | "persons must still comply with all applicable predicate rule requirements for validation (e.g., 21 CFR 820.70(i))"; FDA recommends "a justified and documented risk assessment" (229–230) |
| Audit trails | 11.10(e) and (k)(2), and the matching 11.30 requirement | 240–245 | Predicate rules on "date … time, or sequencing of events", and "any requirements for ensuring that changes to records do not obscure previous entries" |
| Copies of records | 11.10(b), and the matching 11.30 requirement | 278–282 | "reasonable and useful access to records during an inspection"; copies in PDF, XML or SGML are acceptable (284–290) |
| Record retention | 11.10(c), and the matching 11.30 requirement | 300–304 | Predicate rule retention requirements; archiving to PDF, microfilm or paper is acceptable (310–312) |
| Legacy systems | *All* of Part 11 | 259–270 | Only systems operational before 20 August 1997 that meet all predicate rules; not relevant here |

**Where FDA is lenient: scope.**  FDA "intends to interpret the scope of
part 11 narrowly" (lines 158 to 162):

- records "that are not required to be retained under predicate rules, but
  that are nonetheless maintained in electronic format, are not part 11
  records" (179–181); FDA recommends that you "determine, based on the
  predicate rules, whether specific records are part 11 records" and
  "document such decisions" (182–183);
- if computers are used to generate paper printouts and persons "rely on the
  paper records to perform their regulated activities", Part 11 generally
  does not apply (166–171);
- "paper and electronic record and signature components can co-exist (i.e.,
  a hybrid situation)" (316–318), including "handwritten signatures executed
  to electronic records" (footnote 8).

**Where FDA is not lenient.**  The discretion "is limited to specified part
11 requirements" (128–129).  FDA "intend[s] to enforce all other provisions
of part 11 including, but not limited to" (131), lines 135 to 147:

- "limiting system access to authorized individuals" (11.10(d));
- "use of operational system checks" (11.10(f));
- "use of authority checks" (11.10(g));
- "use of device checks" (11.10(h));
- that people who develop, maintain or use the systems "have the education,
  training, and experience to perform their assigned tasks" (11.10(i));
- "written policies that hold individuals accountable for actions initiated
  under their electronic signatures" (11.10(j));
- "appropriate controls over systems documentation" (11.10(k)(1));
- the corresponding controls for open systems (11.30);
- **"requirements related to electronic signatures (e.g., §§ 11.50, 11.70,
  11.100, 11.200, and 11.300)"** (146–147).

**Time zones.**  Footnote 5: FDA does "not expect you to record the signer's
local time", but time stamps "should be implemented with a clear
understanding of the time zone reference used", explained in system
documentation.

**Implications for this design.**

1. *Rows 1, 2, 3, 5 and 6 are fully enforced* (11.100, 11.70, 11.50(a)(3),
   11.200/11.300, 11.50(b)).  This is why they are the hard part of the
   design.
2. *Row 4 splits.*  The date and time *of a signature* (11.50(a)(2)) is
   enforced, so signatures need a reliable time and RFC 3161 timestamps
   remain justified.  General audit trails (11.10(e)) are under discretion,
   so timestamping every merge and the independent event log (Section 5.4)
   are optional, risk-based controls, unless a predicate rule requires an
   audit trail (as ICH E6(R2) 5.5.3(c) does for clinical trial data).
   Showing UTC with the zone stated (row 6) meets footnote 5.
3. *Validation (pitch Section 8.2) remains, but is risk-based*, driven by
   predicate rules.  The guidance notes that "validation would not be
   important for a word processor used only to generate SOPs" (231–232),
   which supports proportionate validation of the forge when used for
   document authoring, as distinct from the signature tooling.
4. *The narrow scope supports Section 5.2.1:* the electronic-signature SOP
   should determine and document, per record type, which records are Part 11
   records under the predicate rules.  This cannot be declared for a whole
   system: "issues are not Part 11 records" holds only for issues that no
   predicate rule requires.  For required records, the SOP designates the
   signed snapshot as the record of reference and the issue as a working
   tool, which holds only if snapshots contain all required content and
   practice matches the SOP (Section 5.2.1; guidance lines 185–198).
5. *Enforced 11.10 controls already have homes in the design:* access control
   (forge permissions), authority checks (signer registry authorising roles,
   checked by CI), training (signing eligibility tied to the training matrix,
   Section 6.7.8), accountability policies (the electronic-signature SOP),
   and systems documentation (kept under git).
6. *Hybrid signatures are explicitly accepted*, supporting Family C
   (handwritten signatures on rendered copies, Section 6.5).

**Status of the guidance.**  It is non-binding ("do[es] not establish legally
enforceable responsibilities", lines 52–54), and Part 11 itself "remains in
effect" (49–50).  The rulemaking it anticipated has not, as far as found,
taken place.  FDA's guidance page lists it as *Final*, with no indication that
it has been withdrawn or superseded (checked 2026-10-23).

**Later related guidance (searched 2026-10-23); neither replaces it:**

- *Electronic Systems, Electronic Records, and Electronic Signatures in
  Clinical Investigations: Questions and Answers* (final; dated 26 September
  2024, announced in the Federal Register on 2 October 2024).  It finalizes a
  March 2023 draft and supersedes the 2007 guidance *Computerized Systems Used
  in Clinical Investigations*.  It is said to "expand upon recommendations on
  the risk-based approach to validation of electronic systems described in"
  the 2003 guidance, and clarifies Part 11's applicability to real-world data
  sources submitted to FDA.  Scope: clinical investigations of medical
  products, foods, tobacco products and new animal drugs.  **Read
  2026-10-23; summarised in Section 3.2.**
  https://www.govinfo.gov/content/pkg/FR-2024-10-02/html/2024-22562.htm
- *Computer Software Assurance for Production and Quality System Software*
  (final September 2025; an update reportedly issued February 2026
  **(verify)**).  Risk-based assurance for software used in device production
  and quality systems; supplements the 2002 *General Principles of Software
  Validation* and supersedes its Section 6.  Relevant to validating the QMS
  tooling (pitch Section 8.2) in the device domain; its treatment of Part 11
  not yet checked.

### 3.2 FDA's 2024 Q&A on Electronic Records in Clinical Investigations

Source: FDA, *Electronic Systems, Electronic Records, and Electronic
Signatures in Clinical Investigations: Questions and Answers* (October 2024,
Revision 1; docket FDA-2017-D-1105).  Local copy: `refs/fda2024part11qa.pdf`.
Read 2026-10-23.  Quotations are from the guidance; question numbers (Q1 to
Q29) are its own.

**Scope, and how it applies to obs-qms.**  The guidance "expands upon
recommendations in the [2003] guidance … that pertain to clinical
investigations conducted under 21 CFR parts 312 and 812" (drug and device
studies under an IND or IDE).  Non-interventional studies, including those
with protocol-specified data collection, are not clinical investigations
under part 312 (FDA's 2023 RWE guidance, `refs/fda2023rwe.pdf`), so for
obs-qms it applies *by analogy* and through the data once someone submits it.
Two passages make the analogy strong:

- Q1: "Regardless of how the data were originally generated, maintained, or
  retained, sponsors are responsible for ensuring the quality and integrity
  of the data they submit."
- Q2 (foreign studies not under an IND): "the quality, integrity, and
  authenticity of the data submitted to FDA should be equivalent to that of
  the data collected under an IND."

Sponsors who later use obs-qms data will hold it to this standard, so it is
the right benchmark even where not formally binding on the institution.  It
also confirms that FDA "continues to apply a narrow and practical
interpretation of the part 11 regulations as described in the 2003 part 11
guidance" (Section II).

**Which records are in scope** (Section III.A): "Records needed for FDA to
reconstruct a clinical investigation that are maintained and retained under
predicate rules in electronic form in place of paper form or where the
electronic record is relied on to perform regulated activities", and
"Records submitted to FDA in electronic form under predicate rules".

**Real-world data vs study-specific data (Q1).**  FDA "does not intend to
assess compliance of an electronic health record (EHR) system … or other
electronic systems that are sources of real-world data (RWD) with part 11",
listing "imaging records" among the examples created "during the course of
patient care".  But "Once the electronic record enters the sponsor's
electronic data capture (EDC) system, FDA intends to assess compliance with
part 11."  For obs-qms, whose main outputs are study-specific data (data
collected under the protocol, not routinely collected in care), Part 11
applies to the institution's own systems wherever a predicate rule requires
the records or the records are submitted.

**What inspectors focus on.**  Q8 (sponsors) and Q9 (clinical investigators)
list the focus areas; under obs-qms's sponsor-investigator model, both apply:

- data collection, handling, security and management plans and procedures;
- the system life cycle "from design and implementation to decommissioning";
- processes ensuring records "are not altered in value or meaning";
- access control; change control; contracts with IT service providers;
  CAPA; training records;
- for each investigation, documentation of the electronic systems used and
  "a diagram that depicts the flow of data from data creation to final
  storage of data";
- documentation, as risk warrants, of system setup, validation, user
  acceptance testing, change control, account management, data migration,
  backup and recovery, alternative data entry, audit trails, training, and
  roles and responsibilities.

The guidance cites FDA's inspection programmes 7348.810 (sponsors and CROs,
`refs/fdacpgm7348-810.pdf`) and 7348.811 (clinical investigators and
sponsor-investigators, `refs/fdacpgm7348-811.pdf`) **(not yet read)**.

**Provisions that bear on this design.**

| Q | What it says | Implication |
|---|---|---|
| Q3 Certified copies | A copy kept "in place of" an original "should be a certified copy that includes the date and time when the copy was created", verified "by a dated signature or by generation through a validated process", including "the associated metadata of the original record" | The issue-snapshot step (Section 5.2.1) should be a validated process, and snapshots should carry the issue's metadata |
| Q5 Retention | Backups "stored in a secure electronic location separate from the original records"; backup and recovery logs; when "a contract with a hosted system ends, sponsors should ensure that the metadata are obtained and retained" | Mirrors, export tooling and the forge-migration concern (pitch Section 5.3) |
| Q7 Validation | Risk-based validation considering "the intended use of the system", "the purpose and importance of the data", and "the potential of the system to affect … participants or the reliability of trial results"; may rely on the IT provider's documentation | Pitch Section 8.2: proportionate validation of forge, CI and signing tools |
| Q10 Provider audits | "FDA will generally not review audit reports of the IT service provider's electronic systems", citing CPG Sec. 130.300 (`refs/fdacpg130-300.html`) | CPG 130.300 is likely a better US citation than ICH E6 for the "routinely inspectable vs internal" point (pitch Section 5.2) **(read it)** |
| Q11 Security | Access controls based on a "documented risk assessment"; may include "multifactor authentication"; keep a dated record of users' access rights and changes; systems should "limit the number of login attempts and … record unauthorized login attempts" | Forge membership and audit logs; hardware tokens lock after wrong PINs; contrast DearAuditor's PIN (Section 6.7) |
| Q12 Audit trails | Must capture "all changes made to the electronic record, the individuals making the changes, and the date and time" and "should include the reasons"; "protected from modification and from being disabled"; components include "the old value and the new value".  The 2003 discretion is restated, but "it is nonetheless important to have audit trails" | Git fits well (diffs = old and new values; commit author; commit message = reason), but the bar in clinical settings is higher than "optional" |
| Q14 Date and time | "Controls should be in place to ensure that the system's date and time are correct"; "the ability to change the date or time should be limited to authorized individuals with system administrator roles"; indicate the time zone or use GMT | **Gap for plain git:** commit dates are set by each user's computer.  Forge server times or RFC 3161 timestamps on merges (Section 5.4) address it |
| Q15 Training | Training before use, when systems change, documented | Training matrix, and tying signing eligibility to training (Section 6.7.8) |
| Q17 to Q19 IT service providers | Written agreements (service-level or quality agreements) with IT providers; documentation of oversight; FDA may inspect providers | GitHub, GitLab, Cloudflare and timestamping authorities are IT service providers; SOPs need provider agreements and oversight |
| Section III.E | "Any changes made to the record, including those subsequent to the electronic signature, must be reflected in the audit trail"; where a signature cannot go in the signature block, an "electronic testament" should be placed elsewhere | Render-time Approvals table (Section 5.3.1) fits; git history records post-signature changes |
| Q24 Methods | Valid methods include "computer-readable ID cards, biometrics, digital signatures, and username and password combinations"; commercial services must conform to part 11 | Explicit support for cryptographic signatures (Section 6.2), and for tokens as ID-card equivalents |
| Q25 Drawn signatures | Signatures drawn with a finger or stylus "are considered handwritten signatures" and must be linked to the record | Variant of Family C (Section 6.5) |
| Q26 Identity verification | Methods "may include … official Government-issued identification, security questions, or strong digital login credentials accompanied by multi-factor authentication or video observation" | Concrete options for 11.100(b) at signer registration and token issuance |
| Q27 Biometrics | Biometric signatures "must be designed to ensure that they cannot be used by anyone other than their genuine owners" | Relevant if biometric unlock (Section 6.5, A3/A4) is treated as a biometric signature |
| Q29 Non-repudiation letter | Required; "Organizations may submit one letter of non-repudiation to cover all the electronic signatures used by that organization" | One letter per institution (11.100(c)) |

**Other guidance it points to** (its appendix; saved in `refs/`, not yet
read): *Electronic Source Data in Clinical Investigations* (2013,
`refs/fda2013esource.pdf`), probably the most relevant to obs-qms data
capture (data originators, data element identifiers); *Use of Electronic
Health Record Data in Clinical Investigations* (2018, `refs/fda2018ehr.pdf`);
*Digital Health Technologies for Remote Data Acquisition in Clinical
Investigations* (2023, `refs/fda2023dht.pdf`); ICH E6(R3), issued by FDA as
final guidance in September 2025 (`refs/fda2025e6r3.pdf`).

## 4. The Baseline: Git Plus a Forge

The comparison throughout is against **git plus a forge**, not plain git.
When Alice approves a pull request, she does so in a forge session she logged
into with her username and password (and often MFA or institutional single
sign-on).  The forge records the approval in its database as a *review
record*, roughly:

```
pull request: 42
reviewer:     alice
state:        APPROVED
commit:       abc123
submitted at: 2026-10-22 15:04 UTC
```

The content she approved (commit `abc123` and its files) is in git.  The
fact that she approved it is not: it is a row in the forge's database.  (On
GitHub, for example, it is exposed through the API as a "pull request review"
with a `commit_id` field.)

## 5. Requirement-by-Requirement Analysis

### 5.1 Row 1: Identity (11.100(a)(b), 11.200, 11.300)

**What git plus a forge provides.**  Each approval is recorded against a
forge account.  Accounts are unique and authenticated, so if accounts are
never shared, approvals are "unique to one individual" (11.100(a)).  The
organization verifies the person's identity when the account is created
(11.100(b)); this is procedural, and institutional single sign-on largely
handles it because the university has already verified its staff.  Password
rules come from the forge or the single-sign-on system (11.300).  The
free-text author name in a commit stops mattering, because the approval
record, not the commit author, is what counts.

**Gap 1: authentication happens at login, not at signing.**  This is the main
gap.  Forge sessions last days or weeks, so approving is a single click
inside an existing session.  11.200(a)(1) requires all signature components
at the first signing in a session and at every signing outside a continuous
session.  *Correction (2026-10-22, after the related-work search in Section
6.6):* this is true of GitHub, Gitea and Forgejo, but **not of GitLab**.
GitLab Premium and Ultimate have a merge-request setting, "Require user
re-authentication (password or SAML) to approve", which forces approvers "to
first authenticate with either a password or with SAML"; GitLab's
documentation says it "enables an electronic signature for approvals" and
cites Part 11.  GitHub announced a public preview of "Proof of Presence" on
24 September 2026 (re-authentication or MFA before high-impact actions), but
only for Enterprise Managed Users with Microsoft Entra ID, not yet for pull
request merges, and with a two-hour window after each challenge.  So gap 1
remains for GitHub (outside that preview), Gitea, Forgejo and GitLab Free.

**Gap 2: the "printed name" is not controlled.**  11.50(a)(1) requires the
signer's printed name.  The forge records a username; the display name is
profile text the user can change.  Something under document control must map
each account (or signing key) to a legal name.

**Gap 3: administrators can act as other users.**  On self-hosted GitLab, and
reportedly GitHub Enterprise Server **(verify)**, an administrator can
impersonate a user; any administrator with database access can also edit
records directly.  That lets one person misuse another's signature, contrary
to 11.200(a)(3).  Procedural controls (audit logging, two-person
administration) mitigate this but do not remove it.

**Conclusion for row 1.**  The forge establishes *who* the approver is.  It
does not prove that the person was present and authenticated *at the moment
of approval*, and it leaves the printed name and administrator
impersonation unresolved.

### 5.2 Row 2: Signature/Record Linking (11.70)

**What git plus a forge provides.**  The review record names the commit the
reviewer approved, so the forge knows which version was approved.  Forges can
also discard approvals when new commits are pushed (GitHub: "dismiss stale
pull request approvals"; GitLab and Gitea have equivalents).

**Gap 1: approvals can be transferred by an ordinary action.**  If stale
approvals are not discarded, Paul can push new content after Alice approves
and merge anyway; her approval then stands for text she never saw.  On GitHub
this setting is believed to be opt-in **(verify each forge's default)**.  It
can be fixed by configuration, but the QMS would have to require it and
verify that it stays on.

**Gap 2: the approval record is in the forge's database, not in git.**  The
record that ties Alice's approval to commit `abc123` (Section 4) is a
database row.  An administrator can edit it without trace; nobody outside the
forge can check it independently; it is only as trustworthy as the forge.

**Gap 3: approval records do not survive leaving the forge.**  Because they
are not in git, they may be lost when migrating between forges.

**Gap 4: after merging, the approved commit may not be on `main`.**  With
"squash" or "rebase" merges the forge creates new commits, so commit `abc123`
never appears on `main`.  The content is usually identical, but proving that
takes reconstruction.

**Gap 5: a pull request approval covers the whole change.**  If a pull request
changes three SOPs, one approval covers all three, with no record of which
document revision was signed.

**Conclusion for row 2.**  The forge's link between approval and content is
real but configurable, editable and forge-bound.

**Status of row 2 (2026-10-22): solved by design for documents stored as
files, and for issue-based records via signed snapshots (Section 5.2.1).**

*How it is solved.*  Each signature is a signed tag on the document's blob
(Section 6.2).  The tag names the content by its hash, and the signature
covers that name, so the link is part of the signed data rather than a
separate record.  Against each part of 11.70:

- *Linked:* the content hash is inside the signed tag object.
- *Copied or otherwise transferred:* re-pointing Alice's tag at other content
  changes the signed data, so verification fails; making a new tag needs her
  private key (on her token, behind her PIN); reusing her tag unchanged fails
  because CI compares its hash with the actual file; presenting it as
  covering another file with identical content fails because CI checks the
  signed document name and path.  None of these is possible "by ordinary
  means".  (Contrast the forge approval, which an ordinary push could
  effectively transfer if stale approvals were not discarded.)
- *Excised:* deleting a tag erases evidence but does not falsify the
  document.  Protected tags prevent deletion by ordinary users; CI on `main`
  fails any approved revision lacking its required signatures, so deletion is
  detected; mirrors and backups keep copies.
- *Independent of the forge:* no reliance on stale-approval settings; immune
  to squash or rebase merges (the document content on `main` is unchanged);
  survives migration.

*Dependencies* (conditions the solution relies on, not reasons to reopen it):

1. **Hash strength.**  Everything rests on the blob hash being infeasible to
   forge.  Git's hardened SHA-1 detects known collision attacks; SHA-256
   repositories would remove the concern but have limited forge support
   (verify).  State as a limitation.
2. **Protected tags are a forge feature.**  Prevention of deletion relies on
   the forge; detection (CI, mirrors) does not.  Excision is "prevented by the
   forge, detected independently".
3. **Trusted time (row 4).**  If a key is later revoked (e.g. lost token),
   deciding whether a signature was made before revocation needs a trusted
   time; the tag's own date is the signer's clock.  Long-term validity of
   signatures therefore depends on row 4.
4. **Validation of the verifier.**  CI enforces all of the above, so it must
   be validated (pitch Section 8.2).

#### 5.2.1 Issue-Based Records

**The problem.**  The pitch (Section 5.1) puts nonconformities, CAPAs and
audit findings in forge issues.  An issue's title, description, comments,
labels and open/closed history live in the forge's database, not in git, and
can be edited at any time.  The signature design needs *fixed bytes to sign*;
issues do not naturally have them.

This is purely a row 2 (linking) question.  Authentication is row 5 and is
independent: if Alice signs with something only she controls (a device key,
or a re-authenticated login), someone impersonating her in the forge's web
interface cannot produce her signature.

**Which issue records need signatures at all.**  Part 11's signature rules
apply only where a predicate rule (e.g. ICH E6, or ISO 13485 under FDA's
QMSR) requires a signature or approval.  Many issue-based records need only to
exist and be retained.  The practical problem is therefore specific *approval
moments* in an issue's lifecycle (e.g. "CAPA plan approved", "CAPA closed as
effective", "audit report approved"), which the QMS lists per record type.

**Are issues Part 11 records?  Per record type, not as a blanket rule.**
FDA's 2003 guidance (Section 3.1) gives two tests: a record is a Part 11
record if it is required by a predicate rule and kept electronically "in
place of paper format" (lines 178–179), or kept electronically "in addition
to paper format" and "relied on to perform regulated activities" (185–187).
FDA "may take your business practices into account in determining whether
part 11 applies" (193–194).  So a blanket statement that "issues in a
git-forge QMS are not Part 11 records" does not hold: if a predicate rule
requires a CAPA record and staff carry out and document the CAPA in an issue,
that issue is a Part 11 record whatever the SOP says.  What *is* reasonable:

1. *Many issues are not Part 11 records.*  Issues used for task tracking,
   discussion, planning or questions, where no predicate rule requires a
   record, fall outside Part 11 entirely (lines 179–181).  The SOP identifies
   these record types and documents the decision (182–183).
2. *For required records, designate the record of reference.*  FDA recommends
   that you "determine in advance whether you plan to rely on the electronic
   record or paper record to perform regulated activities" and "document this
   decision (e.g., in a Standard Operating Procedure (SOP), or specification
   document)" (195–198).  In this design the record of reference is the
   **signed snapshot** in git (a Part 11 record, with all the design's
   controls), and the issue is the **working tool** used to produce it.  This
   is defensible only if:
   - each snapshot contains *everything* the predicate rule requires
     (investigation, actions, outcomes, approvals), not only the final
     approval; if required content lives only in the issue between
     snapshots, the issue is in practice still the record;
   - practice matches the SOP: staff, auditors and inspections rely on the
     snapshots, not on the live issue.
3. *The paper route* (print, rely on the printouts, which meet the predicate
   rules; lines 166–171) is legitimate but gives up most of the point of a
   git-based QMS.

*For obs-qms specifically,* it is not always clear that any predicate rule
applies to an academic institution conducting an observational study; the
data may become regulated only when someone uses it in a submission.  The
2024 clinical-investigations Q&A guidance (Section 3.1) clarifies Part 11's
applicability to real-world data sources and may settle which obs-qms
records are Part 11 records at all.  To read before writing the SOP step.

*Suggested SOP wording:* "Part 11 applicability is determined per record
type, based on the predicate rules, and documented in [the SOP / a
record-type register].  Forge issues used for tracking, discussion and
planning are not records required by predicate rules and are not Part 11
records.  For each record type required by a predicate rule, the record of
reference is the signed snapshot committed to the repository at each defined
signature point, which must contain all content the predicate rule requires;
the forge issue is a working tool used to produce it."

**Recommended: a signed snapshot committed to git.**  At each defined
signature point:

1. CI (or the signing helper) writes the issue's current state (description,
   comments, labels, status history) in a defined, deterministic format and
   commits it to git, e.g. `records/capa/CAPA-012/closure-approval.md`;
2. the signers review it and sign it exactly as they would an SOP: a signed
   tag on that file's blob, with the chosen authentication (row 5), a trusted
   timestamp (row 4), and rendering (row 6);
3. linking is then identical to documents: the signature is bound to the
   snapshot's hash, cannot be moved to other content, and anyone can verify it
   from git.

Once the snapshot exists, an issue record *is* a file, and every row is solved
by the same mechanism.  The issue remains the working tool (lifecycle,
discussion, assignment); the snapshot is the signed record.  Edits made to
the issue after a snapshot are not covered by its signatures, which is
correct: the snapshot is what was approved.  DearAuditor does something
similar for training records, hashing the issue body (Section 6.7.3); the
snapshot captures the whole issue and keeps it in git.

Remaining decisions are procedural:

- *when* snapshots are taken: the signature points per record type;
- *what* goes in them: which fields, all or selected comments, how status
  changes are shown;
- an *Approvals table* in each snapshot listing the required roles, so the
  existing CI checks and rendering apply.

*Snapshots as certified copies.*  If the snapshot is kept *in place of* the
issue as the record of reference, FDA's 2024 Q&A (Section 3.2, Q3) treats
it as a copy that should be a "certified copy": verified "by a dated
signature or by generation through a validated process", including the
original record's metadata.  So the snapshot step should be a validated
process, and each snapshot should carry the issue's metadata: who wrote each
comment and when, status changes with dates, and edit history.

**Alternative: content preserved in an independent event log.**  Forges can
send events to an outside system as they happen.  If that log captures *full
content* and is *complete*, it shows exactly what the issue said when Alice
signed, so it can play the snapshot's role:

1. the helper fetches the issue's current state, writes it in the defined
   format, and computes its hash;
2. Alice reviews and signs the hash (row 5), with a trusted timestamp (row 4);
3. the signature is stored (as a detached signature file in git, or in the
   log, since a git tag must point at a git object), but the content is not
   committed: the log holds it;
4. to verify later, the issue is rebuilt as of the signing time by replaying
   the log, serialised in the same format, hashed, and compared with the
   signature.

Which event sources qualify: *webhooks* (all forges, including Gitea and
Forgejo) generally carry content: the full description of a new issue, each
new comment, and for edits both the new text and what it changed from.
*Audit logs* (the enterprise streaming features of GitHub and GitLab)
typically record *that* something happened without the text, which is not
enough on its own **(verify per forge)**.

| | Snapshot committed to git | Content kept in the log |
|---|---|---|
| Where the signed bytes live | In git, as a file | Rebuilt from the event log |
| Verification | Hash the file and check the signature, with standard tools | Replay the log to the signing time, serialise, hash, check; needs replay code and log access |
| What must be exactly right | Only the snapshot step, run once at signing | Serialisation *and* replay must reproduce the original bytes years later; the log must be complete |
| Signature storage | Signed tag on the snapshot's blob, as for documents | Elsewhere (detached signature file in git, or in the log) |
| What else it gives you | Little beyond the signed record | A full, independent history of every issue, signed or not (Section 5.4) |
| New components | A snapshot step | Log receiver, write-once storage, replay and serialisation code, reconciliation job |

*Recommendation.*  Both satisfy linking.  The snapshot is simpler and more
robust for signatures: the exact signed bytes sit in git, and verification is
the standard check used for every document.  The log-based approach depends
on rebuilding those bytes correctly from an event stream, potentially years
later, which is more to get right and to validate.  The two combine
naturally: the snapshot is "the log's view of the issue at the signing
moment, written down".  An institution that runs an independent log anyway
(for its audit-trail benefits, Section 5.4) can generate snapshots from it,
and the log then independently confirms that each snapshot faithfully
reflects the issue's history.

**Other options considered.**  (a) Keep records that need signatures as files
from the start (e.g. `CAPA-012.md` changed by pull requests), with the issue
used only to track work: fully consistent, but clunkier, and gives up much of
what makes issues convenient; reasonable for record types where a pull
request workflow feels natural.  (c) Exclude issue-based records from Part 11
signatures: honest but leaves out the records (CAPAs, audits) that most often
need approval.

**Pull requests: the same reasoning applies.**  A pull request to a
controlled document almost always *produces* a Part 11 record, provided a
predicate rule requires the document (e.g. device documents under the QMSR,
whose ISO 13485 clause 4.2.4 requires that document changes be reviewed,
approved and identified; TMF essential documents in clinical research).  But
the record is the approved revision and its change record, not "the pull
request" as such, and a pull request mixes content that lives in different
places:

| Part of the pull request | Where it lives | Part 11 status |
|---|---|---|
| The new document revision | git (a blob) | Part 11 record |
| What changed (the diff) | git (commits) | Part of the record's audit trail |
| Who approved, with what meaning, when | Signed tags and timestamps in git | The Part 11 signatures |
| Why it changed (reason for change) | Pull request description and/or commit message | Required change-control content (2024 Q&A, Q12), so part of the record |
| Review discussion, comments, CI results | The forge's database | Working material, *unless* required content exists only there |

If the reason for change, or a reviewer's required comment, exists only in
the pull request thread, that thread is part of the Part 11 record, in the
forge's database: the issues problem again.  Two ways to handle it:

1. **Put the required change-control content into git** (default).  The
   merge commit message is generated from the pull request template and
   carries the reason for change, the pull request number and the linked
   issue; signatures are tags as designed; CI checks that the merge commit
   contains a reason-for-change section.  The pull request thread is then a
   working tool, defensible on the same terms as issues: everything the
   record needs is in git, and practice relies on git.
2. **Snapshot the pull request at merge**, exactly like the issue snapshot:
   description, review comments with authors and times, approvals and CI
   results, committed as a file and treated as a certified copy (Q3).  More
   complete but heavier.  Use where an SOP requires review comments
   themselves to be retained (e.g. design reviews under device design
   controls).

### 5.3 Row 3: Meaning of the Signature (11.50(a)(3))

**The requirement.**  A signed record must clearly indicate "the meaning
(such as review, approval, responsibility, or authorship) associated with the
signature" (11.50(a)(3)), and that meaning must be "subject to the same
controls as for electronic records" and appear in any human-readable form
(11.50(b)).  Meaning matters because the same person's signature can attest
to quite different things: "I wrote this", "I checked this", "I approve this
for use", "I take responsibility for this".

**What git plus a forge provides.**

- A commit implies, at most, authorship of the change.  It says nothing about
  review or approval.
- A pull request review has a state: on GitHub, "Approved", "Changes
  requested" or "Commented"; GitLab and Gitea are similar.  "Approved" is a
  meaning, but only one: it cannot distinguish a peer review from a QA
  approval, or record that someone is signing as the document's author.
- GitLab Premium approval rules can be named (e.g. "QA approval"), and
  CODEOWNERS can require particular reviewers, which goes some way towards
  role-specific approvals **(verify whether the rule name is stored with each
  approval)**.

**Gaps.**

1. **Too few meanings.**  One "Approved" state cannot express the distinct
   meanings a QMS needs (authorship, technical review, QA approval).
2. **The meaning is not under record controls.**  The review state is a field
   in the forge's database, with the same problems as row 2: editable by an
   administrator, not verifiable outside the forge, not portable.
3. **No controlled definition.**  Nothing defines what "Approved" commits the
   signer to.  A meaning is only useful if signers and readers understand it
   the same way.

**How the design addresses it.**

1. **The meaning is a field in the signed message** (`Meaning: Approval`;
   Section 6.2).  The signature covers it, so it cannot be changed without
   breaking verification (gap 2), and it travels with the tag.
2. **A controlled vocabulary of meanings, taken from the Approvals table.**
   Every obs-qms document (QM-001 and SOP-001 to SOP-016, checked
   2026-10-22) has the same table in its header:

   ```
   **Approvals**

   | Role | Name | Signature / Date |
   |------|------|------------------|
   | Author |  |  |
   | Approver |  |  |
   | QA Representative |  |  |
   ```

   Its three roles are the vocabulary.  The electronic-signature SOP defines
   each as a signature meaning (draft wording):

   | Role in table | Signature meaning | Definition |
   |---|---|---|
   | Author | Authorship | "I wrote or revised this document and it is complete and accurate to the best of my knowledge." |
   | Approver | Approval | "I approve this document for use." |
   | QA Representative | QA Approval | "This document meets the requirements of the QMS." |

   (Gaps 1 and 3.)
3. **The helper shows the meaning and its definition before signing,** and
   offers only the roles listed in that document's Approvals table, so the
   signer knows exactly what they are attesting to at the moment they sign.
4. **The Approvals table is the required-signatures rule.**  Rather than a
   separate configuration file, CI reads each document's Approvals table and
   requires one valid signature for each role listed, signed by a person the
   signer registry authorises for that role.  A document or record type that
   needs different signatures simply has a different table.  The rule lives
   in the document, under the same change control as its content: one source
   of truth.  In the Paul/Alice/Bob example, Paul signs *Authorship* and Alice
   and Bob sign *Approval* and *QA Approval*.
5. **Separation of duties** (a QMS norm, not a Part 11 requirement): CI can
   refuse an *Approval* or *QA Approval* by the same person who signed
   *Authorship* of that revision.
6. **The meaning appears in rendered copies** (row 6), in the Approvals
   table, filled at render time (Section 5.3.1).

**Status of row 3: solved by design.**  The meaning is part of the signed
data, defined by the Approvals table's roles, shown to the signer, enforced by
CI per document, and rendered in output.  Remaining work is procedural:
writing the role definitions into the electronic-signature SOP.

#### 5.3.1 The Approvals and Document Control tables must stay blank in source

**The Approvals table.**  Names and dates must never be typed into the
Approvals table in the markdown source, for two reasons:

1. *Typed text is not a signature.*  Anyone with commit access could type
   "Alice Smith / 2026-10-22"; it is a claim, not proof (as with the metadata
   file, Section 6.1).
2. *Filling it in breaks the signatures it records.*  A signature covers the
   document's exact content (its blob hash).  Writing Alice's name into the
   table after she signs changes the content and therefore the hash, so the
   content on `main` no longer matches what Alice (or Bob) signed, and every
   signature fails verification.  A document cannot contain its own
   signatures, because adding them changes the document.

**Resolution: fill the table at render time only.**  The source table stays
blank, listing only the roles required.  When CI renders a PDF or docx, it
finds the verified signature tags for that exact document version and fills
each row with the signer's printed name (from the signer registry), the
trusted date and time (row 4), and the meaning, plus a note such as
"Electronically signed; verify: tag `sig/SOP-002/…`".  The rendered copy shows
the signatures (11.50(b)); the source is unchanged, so signatures keep
verifying; every value comes from a verified signature, not typed text.  CI
can also check that source Approvals tables stay blank.

**The Document Control table.**  Each document also has:

```
| Document ID | Revision | Effective date |
|-------------|----------|----------------|
| SOP-002 | _(assigned on release)_ | _(assigned on release)_ |
```

"Assigned on release" means filled after approval, which hits the same
problem.

- *Revision* is fine: it can be set in the pull request before anyone signs,
  so the signed content already says "Rev 4".  CI checks that the signature's
  `Document: … Rev 4` matches the header.
- *Effective date* is the problem.  The pitch (Section 5.1) merges on approval
  and relies on each document's effective date so that a revision can be
  approved before it takes effect (e.g. while staff are retrained).  Writing
  the date into the file after approval would change the content and break
  the signatures.  Options:
  - **(a) Set it before signing.**  The author puts the planned effective date
    in the pull request and approvers approve it as content.  Simple; but if
    the date slips, changing it is a new revision needing re-signing.
  - **(b) Keep it out of the file.**  Record it as a field in the QA Approval
    signature (e.g. `Effective-Date: 2026-11-15`) or in a small release
    record, and have the render step fill the Document Control table, as for
    the Approvals table.  More flexible and consistent with how signatures
    are handled.

  Decision open.  It affects obs-qms (SOP-002 in particular) and the pitch's
  Section 5.1 sentence "Each document also carries its own effective date".

**Records.**  The same approach works for records stored as files (row 2,
option (a)): a CAPA record file carries its own Approvals table listing the
roles it needs.

### 5.4 Row 4: Date and Time (11.50(a)(2), 11.10(e))

**The requirements.**  A signed record must show "the date and time when the
signature was executed" (11.50(a)(2)).  More broadly, audit trails must be
"secure, computer-generated, time-stamped" and must "independently record the
date and time of operator entries and actions that create, modify, or delete
electronic records" (11.10(e)).  The key words are *secure* and
*independently*: the time must not be something the signer, or anyone else
with an interest in the record, can choose.

Trusted time also matters for row 2 (dependency 3).  If Alice's key is
revoked (for example, her token is lost on 1 December), signatures she made
before that date should remain valid and any made after it should not.
Telling the two apart requires knowing, from an independent source, when each
signature was made.

**What git plus a forge provides.**

- *Git's own dates come from the user's computer.*  Every commit records an
  author date and a committer date; every annotated tag records a tagger date.
  All are taken from the clock of the machine that created the object, and
  can be set to anything (`git commit --date`, the `GIT_COMMITTER_DATE`
  environment variable, or simply a wrong system clock).  Once an object is
  signed, its date cannot be changed without breaking the signature, but the
  signer chose it in the first place.  So a git date is a claim by the signer,
  not an independent record.
- *The forge's dates come from its server.*  When Alice submits a pull request
  review, the forge records `submitted_at` from its own clock; pushes and
  merges are logged with server times too.  These are computer-generated and
  independent of the user.  But, as in row 2, they live in the forge's
  database: editable by an administrator, not verifiable outside the forge,
  and not carried by the repository.  Some are also short-lived: GitHub's
  public events API, for example, keeps only recent events **(verify
  retention)**; full audit logs are an enterprise feature on some forges.

**Gaps.**

1. The time inside a signed tag is the signer's own clock: not independent.
2. The forge's server times are independent, but forge-bound and editable,
   and do not attach to the signature itself.
3. Without trusted time, a revoked key cannot be handled correctly (row 2,
   dependency 3).

**Approaches considered.**

1. **Forge receipt time.**  Use the time the forge received the pushed
   signature tag.  Independent, but stored in the forge's database (and not
   always retained), so it has the same weaknesses as forge approvals.
2. **A CI bot records the time.**  When a signature tag is pushed, a CI job
   records the server time and commits it to the repository.  This moves the
   time into git, but its trustworthiness is that of the bot and the CI
   server's clock, and the bot needs validating.
3. **An RFC 3161 trusted timestamp** (recommended; details below).
4. **The Sigstore transparency log** (gitsign).  Each entry carries a signed
   timestamp from the log.  Comes free with gitsign, but ties trusted time to
   the Sigstore infrastructure; Sigstore also runs an RFC 3161 timestamp
   service **(verify)**, which is approach 3 by another route.
5. **OpenTimestamps**, which anchors a hash in the Bitcoin blockchain.  Free and
   decentralised, and git integrations exist, but confirmation takes hours and
   it adds a blockchain dependency that would be hard to justify to a QA
   department or an auditor.  Not recommended **(verify git integration)**.

**Recommended: RFC 3161 trusted timestamps.**  RFC 3161 is an Internet
standard for *timestamping authorities* (TSAs).  It is the same mechanism
used to timestamp signed software, and in Europe qualified TSAs underpin
legally recognised electronic timestamps under eIDAS.  It works like this:

1. The client computes a hash of the thing to be timestamped (here, the
   signed tag object).  Only the hash is sent, so the TSA never sees the
   document.
2. The TSA returns a *timestamp token*: a small data structure, signed with
   the TSA's own key, stating "this hash existed at time T" (from the TSA's
   clock, which is typically synchronised to a reliable time source).
3. Anyone can later verify the token with standard tools (`openssl ts
   -verify`) and the TSA's certificate.

Several TSAs offer free public service (for example FreeTSA, and the
timestamp servers that certificate authorities such as DigiCert and Sectigo
run for code signing) **(verify terms of use)**; an institution could also run
its own or use a commercial one.

**How it fits the design.**

1. Immediately after Alice's token signs the tag, the helper hashes the
   signed tag object and requests a timestamp token from the configured TSA.
2. The token is stored with the signature and pushed with it.  Storage
   options:
   - a *git note* attached to the tag object (`refs/notes/timestamps`):
     simple, travels with clones that fetch notes, but forges do not display
     notes and may not let them be protected **(verify)**;
   - a *second annotated tag* pointing at the signature tag, whose message
     contains the token: protectable like any tag;
   - a *file* committed by CI to a `signatures/` directory.
   Because the token is self-verifying (it carries the TSA's signature over
   the hash), *where* it is stored does not need to be trusted for
   authenticity: nobody can forge or alter a token without the TSA's key.
   Storage only needs to protect it from deletion (as with signature tags in
   row 2: protected tags, mirrors, CI checks).
3. CI verifies each token against the TSA's certificate and checks that it
   covers the signature tag.  It also compares the TSA time with the signer's
   own tagger date and flags large differences (say, more than a few
   minutes), which catch wrong clocks and attempts to backdate.
4. The *TSA time* is the authoritative "date and time when the signature was
   executed".  It is what the render step prints in the Approvals table (row 6)
   and what decides validity against key revocation dates in the signer
   registry.

**What a timestamp proves, precisely.**  A token proves that the signed tag
existed *no later than* time T.  It does not prove the signature was not made
earlier.  Because the helper requests the token within seconds of signing,
and CI checks it against the signer's own date, the gap is small in practice.
For revocation this is the direction that matters: a token dated before the
revocation proves the signature predates it.

**Long-term validity.**  A TSA's certificate eventually expires, and its
algorithms may weaken.  The standard archival practice is to re-timestamp
older tokens periodically with a current TSA, so the chain of evidence stays
verifiable.  This becomes part of record retention (a periodic CI job).

**Beyond signatures: the audit trail (11.10(e)).**  The same mechanism can
give every change to a controlled document an independent time: CI requests a
timestamp for each merge commit on `main` and stores it the same way.  The
git history then becomes an audit trail whose times are independent of the
people making changes.

**Optional: an independent, append-only event log.**  The forge's own records
(issue edits, comments, approvals, settings changes) live in its database,
which an administrator can change without trace.  An independent log closes
this gap:

- forge events are sent as they happen (webhooks on every forge; audit-log
  streaming on enterprise tiers of GitHub and GitLab **(verify)**) to a
  receiver that writes them to *write-once* storage that cannot be altered or
  deleted for a set period, even by its own administrator (e.g. Amazon S3
  Object Lock in compliance mode **(verify)**);
- entries are hash-chained and the chain periodically timestamped (RFC 3161),
  so tampering with the log itself is detectable; sequence numbers or
  heartbeat events reveal gaps (e.g. webhooks switched off);
- the log server is administered by *different people* from the forge, so
  falsifying the record undetectably requires both: the "collaboration of two
  or more individuals" that 11.200(a)(3) asks for;
- a periodic reconciliation job compares the forge's database with the log;
  direct database edits generate no event, so they show up as mismatches.

What it gives: tamper-evidence for the forge's database; an independent audit
trail with server time (11.10(e)); an independent, portable copy of every
issue's history (11.10(b), (c)), useful even for records never signed.  What
it does not give: authentication at signing (row 5), or a signer's own
binding of an approval to content (row 2).  It records what the forge
reports, so actions done *through* the forge (e.g. an administrator
impersonating a user) are logged as normal events, though some forges also
log the impersonation itself **(verify)**.  It is an optional audit-trail
control, independent of the signature design, and an alternative way of
preserving signed issue content (Section 5.2.1).

**Status of row 4: solvable by design; choices open.**  RFC 3161 timestamps
give an independent, verifiable, portable time for each signature (and
optionally each change), and close row 2's revocation dependency.  Open
choices: which TSA (public, commercial or institutional); how tokens are
stored (note, tag or file); whether merges on `main` are also timestamped.
For clinical-study records, FDA's 2024 Q&A (Section 3.2, Q12 and Q14)
expects audit trails with controlled system date and time; git commit dates
come from each user's computer, so timestamping merges (or relying on forge
server times) is closer to expected than optional in that setting.

### 5.5 Row 5: Authentication at Signing (11.200, 11.300)

**The requirements.**  Section 3 quotes them in full.  In summary:

- every non-biometric signature uses "at least two distinct identification
  components such as an identification code and password" (11.200(a)(1));
- within "a single, continuous period of controlled system access", the
  *first* signing uses all components and later ones at least one component
  "only executable by, and designed to be used only by, the individual"
  (11.200(a)(1)(i)); signings outside such a period each use all components
  (11.200(a)(1)(ii));
- signatures are used "only by their genuine owners" (11.200(a)(2)), and
  misuse "requires collaboration of two or more individuals" (11.200(a)(3));
- the identification codes, passwords and devices are managed (11.300):
  unique, periodically revised, deauthorised when lost, protected against
  and alerting on unauthorised use, and devices tested.

Note that 11.300 explicitly anticipates hardware: (c) speaks of "tokens,
cards, and other devices", and (e) of "testing of devices, such as tokens or
cards".  Hardware tokens are therefore squarely within what Part 11
contemplates.

**What git plus a forge provides** (Section 5.1, gap 1).  Logging in to the
forge uses a username and password (often with MFA), but logging in is not
signing.  Approving a pull request is a single click inside an existing
session that may be days old.  So the forge fails (i), since the first
signing in a session does not re-use all components, and (ii), since
approvals made long after login do not use any.  Session inactivity timeouts
shorten the session but do not add a prompt at the moment of signing.

*Exceptions (Section 5.1, correction):* GitLab Premium/Ultimate can require
password or SAML re-authentication at each approval, which meets the
"all components at each signing" rule for approvals.  GitHub's Proof of
Presence preview re-challenges before some high-impact actions, but not yet
pull request merges, and then allows two hours without another challenge,
which does not fit the rule for separate, non-continuous signings.  Even with
GitLab's setting, rows 2 to 6 still need the evidence format of this design
(the approval record itself remains in GitLab's database).

**How the design addresses it (hardware token, recommended).**

1. *Every signing uses all components.*  The token is configured to require
   the PIN and a touch for each signature.  So every signing satisfies the
   stricter rule (ii), and therefore (i) as well.  There is no "session" to
   reason about: each signature stands alone.
2. *What the two components are.*  Two readings, both satisfied:
   - Part 11's own example: the *identification code* is the key's identity
     (its public key, mapped to a person in the signer registry), and the
     *password* is the PIN;
   - multi-factor reading: *something you have* (the token, from which the
     key cannot be copied) and *something you know* (the PIN).
   Whether FDA would accept this is a regulatory judgment (Section 9), but the
   design meets the requirement under either reading.
3. *Touch defeats silent misuse.*  Requiring a physical touch (user presence)
   means malware on the signer's computer cannot sign in the background, even
   with the token plugged in.
4. *Genuine owners and two-person misuse (11.200(a)(2), (a)(3)).*  Forging a
   signature requires the token *and* the PIN.  No server holds the key, so
   no administrator can sign as someone else.  Issuance must preserve this:
   - the key is generated *on the token*, in the signer's presence;
   - the signer sets their own PIN (the default is changed at issuance), so
     the person issuing the token never knows it;
   - adding the public key to the signer registry is a pull request that a
     second person must approve.
5. *Device and PIN management (11.300).*
   - (a) uniqueness: one token and key per person, enforced by the registry;
   - (b) periodic review: registry entries reviewed periodically (e.g.
     annually, alongside training records); PIN changes per the
     electronic-signature SOP;
   - (c) loss: a lost token is revoked by adding a `valid-before` date to its
     registry entry (the allowed-signers file supports `valid-after` and
     `valid-before`), and a replacement is issued with the same controls as
     the original;
   - (d) unauthorised use: tokens lock after a small number of wrong PINs
     **(verify counts for FIDO2 and OpenPGP)**, and the SOP requires
     immediate reporting of a lost token or locked PIN;
   - (e) device testing: CI verification of every signature exercises the
     token each time it is used; the SOP adds an initial check at issuance
     and periodic test signatures.
6. *Proving the PIN was used.*  With FIDO2 keys (`ed25519-sk`), each
   signature records whether the user was present and verified.  Generating
   the key with `-O verify-required` makes the token insist on the PIN.  In
   OpenSSH 9.6, though, `ssh-keygen -Y verify` does not let the allowed-signers
   file *require* the verified flag, so CI parses the signature and checks the
   flag itself (a small, testable check; the signature format is documented by
   OpenSSH **(verify)**).  An auditor can then confirm from any signature that
   the PIN was entered.  With OpenPGP cards the PIN is enforced by the card
   but leaves no such evidence, which is one reason to prefer FIDO2 keys.

**Revocation, combining rows 4 and 5.**  Because the allowed-signers file
accepts `valid-before`, and `ssh-keygen -Y verify` accepts a `verify-time`
option ("a time to use when validating signatures instead of the current
time"), CI can verify each signature *as of its trusted timestamp* (row 4).
A signature timestamped before a key's revocation then verifies; one
timestamped after does not.  This uses standard OpenSSH features with no
custom revocation logic.

**The other signer options against row 5.**

- *Software SSH key with passphrase:* the passphrase can serve as the
  password, but nothing enforces a prompt per signing (`ssh-agent` caches),
  nothing proves one occurred, and the key can be copied.  Meets 11.200 only
  as a matter of policy.
- *gitsign:* depends on the identity provider forcing a fresh login for each
  signing (in OpenID Connect terms, a request with `prompt=login` or
  `max_age=0`); whether gitsign can request this, and whether an
  institution's provider honours it, needs checking **(verify)**.  Its
  optional credential cache must be off.

**Residual risk: "what you see is what you sign".**  The token has no screen,
so it signs whatever the helper sends it.  Malware that controls the signer's
computer could show one document and have the token sign another; the touch
requirement stops silent signing but not a deceived signer.  Mitigations: the
helper shows the content hash, which CI and the pull request also display, so
a mismatch is visible; reviewers read the change in the forge's web
interface, not only on their own machine; and CI checks that each signature
covers exactly the content in the pull request.  This risk is shared by
essentially all electronic-signature systems and is worth stating, not
solving.

**Status of row 5: solved by design (hardware token, FIDO2 preferred).**  Each
signature requires PIN and touch; issuance and registry controls preserve
two-person misuse; 11.300's device and loss requirements map onto registry
entries, `valid-before` dates and SOP procedures; and with FIDO2 keys the PIN
can be proven from the signature by a CI check.  Open: FIDO2 vs OpenPGP
(FIDO2 recommended), PIN-retry counts, and the regulatory judgment on token
plus PIN.

### 5.6 Row 6: Manifestation in Human-Readable Form (11.50(b))

**The requirement.**  The printed name, date and time, and meaning "shall be
subject to the same controls as for electronic records and shall be included
as part of any human readable form of the electronic record (such as
electronic display or printout)" (11.50(b)).  Two parts, then:

1. the three items must appear wherever a person reads the record, on screen
   or on paper;
2. the displayed items must themselves be controlled: not something anyone
   could type or alter.

A related requirement is 11.10(b): "The ability to generate accurate and
complete copies of records in both human readable and electronic form
suitable for inspection, review, and copying by the agency."

**Where a person can read a controlled document in this system.**

1. The markdown source, viewed in the forge's web interface (an "electronic
   display").
2. A rendered PDF or docx, produced by CI (the pitch's `render.bash` approach).
3. A printout of that rendered copy.
4. Git's own views (`git log`, `git show`, the forge's tag page).

**What git plus a forge provides.**  Forge approvals appear only on the pull
request page, not on the document.  The rendered copies carry no signature
information (obs-qms docx exports today show a blank Approvals table).  And
the markdown source *cannot* show signatures, because writing them into the
file would change its content and break them (Section 5.3.1).

**How the design addresses it.**

1. *The rendered copy is the human-readable form of record.*  CI renders each
   document version and fills the Approvals table from the verified signature
   tags (Section 5.3.1).  For each required role, the row shows:

   | Role | Name | Signature / Date |
   |------|------|------------------|
   | Author | Paul Wighton | Electronically signed (Authorship), 2026-10-22 14:51:12 UTC |
   | Approver | Alice Smith | Electronically signed (Approval), 2026-10-22 15:04:07 UTC |
   | QA Representative | Bob Jones | Electronically signed (QA Approval), 2026-10-22 15:22:40 UTC |

   with a footnote giving each meaning's definition, the document's content
   hash, and the signature tag names, so any reader can verify the copy
   against the repository.
2. *Every displayed value is controlled.*
   - The *printed name* comes from the signer registry, which is under change
     control.  The render uses the registry *as it stood at the signing time*
     (its git history records this), so a later change (e.g. a name change
     after marriage) does not alter past signatures.
   - The *date and time* is the TSA time (row 4), shown in UTC with the time
     zone stated.
   - The *meaning* is the field inside the signed tag (row 3).
   - CI fills the table only from signatures it has verified, and it is the
     only thing that fills it.
3. *Unsigned documents look unsigned.*  If a version lacks any required
   signature, the render marks it clearly (e.g. a "DRAFT: NOT APPROVED"
   watermark and blank signature rows), so an unapproved document cannot be
   mistaken for an approved one.
4. *The source view points to the rendered copy.*  The markdown source shown
   in the forge cannot display signatures.  Two complementary measures:
   - the electronic-signature and document-control SOPs designate the
     rendered copy as the human-readable form of the record, and the source
     as its editable form;
   - the source's Approvals table can carry a fixed line such as
     "Signatures: see the rendered copy" (static text that never changes, so
     it does not affect signatures), and CI publishes the rendered copies
     where staff read them (for example as forge releases or a documentation
     site).
   Whether designating the rendered copy is sufficient for "any human
   readable form" is a judgment to record in the SOP; the forge's tag page
   also displays each signature's message (signer, meaning, date) and, for
   registered SSH or GPG keys, a "Verified" badge, which is a second
   electronic display of the manifestation.
5. *Copies stay accurate (11.10(b)).*  The rendered PDF is a *copy*: someone
   could edit a PDF after rendering.  Because it prints the content hash and
   tag names, anyone can check it against the repository.  Optionally CI can
   also sign the PDF itself (e.g. a PDF digital signature) so that tampering
   with the file is detectable without the repository.  The pitch's Section
   5.1 rule still applies: printed or downloaded copies are marked
   uncontrolled, with the current version on `main`.

**Status of row 6: solved by design.**  The rendered copy shows printed name,
trusted date and time, and meaning for every required role, all drawn from
verified, controlled data, with verification details and a clear draft
marking.  Open: where rendered copies are published; whether CI signs PDFs;
SOP wording designating the rendered copy as the human-readable form.

## 6. Considered Approaches

### 6.1 A metadata file in the repository

**Proposal.**  For each controlled document, keep a companion file in the
repository recording its approvals, for example `SOP-002.approvals.yaml`:

```yaml
- revision: 4
  pull_request: 42
  reviewer: alice
  state: APPROVED
  commit: abc123
  submitted_at: 2026-10-22T15:04:00Z
```

**What it fixes.**  It moves the approval record from the forge's database
into git:

1. It travels with every clone, mirror and backup, so nothing is lost when
   changing forge (fixes row 2, gap 3).
2. Later changes to it are visible in git history, so a retroactive edit is
   tamper-evident instead of silent (partly addresses row 2, gap 2).
3. It can be per document and rendered into each document's signature block
   (addresses row 2, gap 5).

**What it does not fix.**  The file is plain text.  Anyone who can commit to
the repository can write `reviewer: alice, state: APPROVED`.  Git history
shows that the line was added, but a commit's author name is free text, so it
cannot prove Alice wrote it.  The file records a *claim*, not *proof*.

- If people write their own entries, Paul can write Alice's.
- If a CI bot copies approvals from the forge, the file is only as
  trustworthy as the forge's database at the moment of copying, plus the bot
  (anyone who can change its configuration or obtain its credentials can make
  it write anything), and the bot itself needs validating.

It also fails 11.70 directly: copying Alice's entry from one document's
approvals file to another's is a copy and paste, an ordinary means of
transferring a signature.  The entry mentions a commit hash, but nothing
binds the entry to that hash.

**Conclusion.**  A metadata file is the right *content* for an approval
record, but it needs a *signature over it* to become proof.  A signed tag
(Section 6.2) is exactly such a record with a signature attached.  The
metadata file remains useful as a human-readable index generated by CI from
verified signatures (Section 7.6).

### 6.2 Signed tags on document content

**Proposal.**  Each signature is an annotated tag, signed with the signer's
key, pointing at the *blob* of the document being signed (its exact content),
with a structured message:

```
Document: SOP-002 Document and Records Control, Rev 4
Path:     SOP-002--Document_and_Records_Controls_Procedure.md
Signer:   Alice Smith <alice@example.edu>
Meaning:  Approval
Signed-At: 2026-10-22T15:04:00Z
```

**How it addresses row 2.**

| Gap | How the signed tag addresses it |
|---|---|
| Transfer to new content | The signature covers the content hash.  Any change produces a new hash, so the old signature no longer verifies, regardless of forge settings |
| Database record | The link is cryptographic: anyone can check it with `git verify-tag` and the signer registry |
| Lost on migration | Tags travel with every clone and mirror |
| Squash/rebase merges | The *content* on `main` is identical whatever the merge method; CI checks that each document on `main` matches a signed blob |
| Whole-change approval | One signature per document revision; the message names the document and revision |

**Why the blob and not the commit.**  Signing a commit signs a snapshot of the
whole repository, so approving one SOP would appear to approve everything in
it, and a merge or rebase creates new commits that the signature does not
cover.  A blob is exactly one document's content, and it is unchanged by how
the pull request is merged.

**Residual issue: deleting a tag.**  Deleting Alice's tag does not falsify the
document, but it removes the evidence that she signed ("excised").
Mitigations: forges support **protected tags** that ordinary users cannot
delete; CI on `main` refuses approved revisions that lack their required
signatures; mirrors and backups keep tags.  Deletion then becomes detectable.

**Residual issue: identical content under another name.**  Two files with
byte-identical content share a blob hash, so a tag could in principle be
presented as covering the other file.  The tag message names the document
and path, and CI checks that these match.

### 6.3 Signed commits to a metadata file (variant)

Alice could instead add her own entry to the approvals file in a commit
signed with her key.  This also produces proof, but:

1. her commit changes the pull request, so on forges that discard stale
   approvals, Bob's forge approval resets (signatures on the SOP's blob are
   unaffected, since the SOP's content has not changed);
2. simultaneous signers produce competing commits to the same file, and one
   must redo theirs.

Tags are separate objects that change no files, so neither problem arises.

### 6.4 Comparison with Commercial E-Signature Services

**Ordinary use is not Part 11 mode.**  When someone receives a DocuSign
envelope by email, clicks the link, types their name and clicks "Sign", the
only evidence of identity is access to their email inbox: one factor, with
nothing re-entered at signing.  That is valid for contracts, leases and HR
forms, which fall under general e-signature laws (in the US, the ESIGN Act
and UETA), not under Part 11, which applies only to records required by FDA
regulations.

**The vendors sell a separate Part 11 configuration**, which adds the
controls analysed in Section 5 (checked 2026-10-22 from institutional guides
and vendor documentation):

- *DocuSign Part 11 module.*  UCSF's guide for its staff: the signer selects a
  reason for signing from a dropdown (usually "I approve this document"),
  then "will be redirected back to the login page where they will have to
  authenticate again", including for each initials field.  A Saint Louis
  University training handout shows the signature frame carrying the signing
  reason, date and timestamp.  A DocuSign community answer (not official
  documentation) says signers need only a DocuSign account, possibly a free
  one, not a Part 11-enabled account.
- *Adobe Acrobat Sign "Bio-Pharma" settings.*  "Enforced identity
  authentication", requiring signers to "re-authenticate themselves every
  time they apply their signature", and a signing-reason option; signature
  blocks are timestamped.  Only account administrators can enable them.
- *Box Sign* offers Part 11 signature requests, and recently added
  re-authentication and signing reasons for initials fields after previously
  omitting them.

**How they meet the rows.**  Two components = username + password, re-entered
at the signing moment (row 5); meaning = signing reason (row 3); date and
time = server timestamp (row 4); manifestation = signature frame on the
document (row 6); linking = the vendor's certified PDF with its own
tamper-evident seal (row 2).

**"Compliant" is shared.**  Neither vendor claims its product is compliant on
its own.  Adobe's Part 11 white paper frames compliance as shared between
Adobe and the customer and achievable only with proper implementation.  The
customer still validates the configuration, writes SOPs, verifies signer
identities and sends FDA the certification letter (11.100(c)).  The same is
true of this design.

**Implications for this design.**

1. *Part 11 does not require a hardware token or a PIN.*  Password re-entry at
   a trusted server is the conventional approach.  The token is a stronger
   choice, recommended because it removes the need to trust any server and
   suits an open, self-hosted design (Section 7.2).
2. *Server-side signing is the market norm, not an outlier.*  Its risk
   (the operator could sign as anyone) is accepted when the operator is an
   independent, audited third party (Section 7.5, item 4).
3. *A practical hybrid.*  An institution with an existing validated DocuSign
   or Adobe Part 11 account can use it for the signing step only: sign a PDF
   rendered from a specific git version, with the document's content hash
   printed on it, while the QMS stays in git.  Less elegant (signatures live
   outside git, and the link back to the git content is via the printed
   hash), but a realistic adoption path: "Tier 3 today via an existing
   validated e-signature service; natively in git later".

**Sources.**  UCSF IT, "Signing a 21 CFR Part 11 compliant document in
DocuSign" (https://it.ucsf.edu/how-to/signing-21-cfr-part-11-compliant-document-docusign);
SLU DocuSign training handout
(https://mph.slu.edu/medicine/research/-pdf/docusign-training-handout.pdf);
Adobe Acrobat Sign Bio-Pharma settings
(https://helpx.adobe.com/sign/help/adobesign_bio-pharma.html); Adobe Sign 21
CFR Part 11 white paper
(https://adobe.com/content/dam/cc/en/security/pdfs/adobe-sign-compliance-21CFRpt11-wp-ue.pdf);
Box Sign support article
(https://support.box.com/hc/en-us/articles/30096284694163-Support-for-21-CFR-Part-11-initials-field-in-Box-Sign).

### 6.5 The Solution Space for Authentication

**Hardware tokens are not required.**  Only two of the six rows depend on how
the signer authenticates: row 1 (identity) and row 5 (authentication at the
moment of signing).  Rows 2, 3, 4 and 6 (linking, meaning, time and display)
come from *what* is recorded: a record naming the exact content, the meaning
and the signer, with a trusted timestamp, rendered into the Approvals table.
That evidence format works the same whatever authentication sits underneath.

So the question reduces to: *at the moment of signing, what confirms that the
right person, using two components, approved this exact content, and what
evidence of that is left behind?*  There are three families of answer.

#### Family A: the signature is made on the signer's own device

The signer's computer, phone or token makes a cryptographic signature.  The
options differ in where the private key lives and how it is unlocked.

- **A1. Software key with passphrase.**  Key in a file on the laptop,
  unlocked by a passphrase if the user keeps one.  Free; the passphrase can be
  neither enforced nor proven, and the file can be copied (Section 7.2).
- **A2. Dedicated hardware token** (FIDO2 security key, OpenPGP card, PIV smart
  card).  Key inside the token, cannot be copied out; unlocked by PIN, plus
  touch.  Costs a device per person.  With FIDO2, the PIN is provable from the
  signature (Section 5.5).
- **A3. Hardware built into the computer** (a TPM chip on Windows and Linux,
  the Secure Enclave on Macs).  Key inside the chip, cannot be copied out;
  unlocked by PIN or by fingerprint or face (Windows Hello, Touch ID).  No
  device to buy, since most modern laptops have one.  Tools exist (for
  example Secretive on Macs, and TPM-backed SSH agents) **(verify)**, but they
  generally do not record "PIN entered" in the signature as FIDO2 does: the
  authentication is enforced, but not provable from the signature.
- **A4. A phone as the authenticator** (passkeys, via the browser's WebAuthn).
  Key in the phone's secure hardware, unlocked by the phone's PIN or
  biometric.  Pairs naturally with a web signing page (Section 7.5); WebAuthn
  assertions carry a user-verified flag.  *Synced* passkeys (iCloud, Google)
  are copied across the user's own devices, so "cannot be copied" weakens to
  "only the user's own devices"; device-bound passkeys avoid this.
- **A5. gitsign.**  A temporary key, discarded after signing; authentication
  is a login to the institution's identity provider.  Meets row 5 only if
  the provider forces a fresh login (Section 5.5).

*Biometrics.*  Part 11 has a separate rule for biometric signatures
(11.200(b)): they must be "designed to ensure that they cannot be used by
anyone other than their genuine owners".  When a fingerprint or face merely
*unlocks* a key (A3, A4), the signature itself is still key-based, so which
rule applies is debatable.  Record as a regulatory question rather than rely
on it.

#### Family B: a trusted server re-authenticates the signer

The signer proves who they are *to a server* at the moment of signing.  The
server records the approval and seals it with *its own* key: in effect, "Alice
re-authenticated at 15:04 and approved content `3f9c2a…` with meaning
Approval".  That record can still be a signed tag on the document's content,
signed by the server instead of by Alice, so rows 2, 3, 4 and 6 work as
before.

- **B1. Commercial e-signature service** (DocuSign or Adobe Part 11 mode;
  Section 6.4).  Run by an independent, audited vendor; the conventional
  approach.  Signatures live outside git, linked by the content hash printed
  on the signed PDF.
- **B2. A small self-hosted signing service.**  A web page: log in again
  (password, or single sign-on with forced re-authentication and MFA), view
  the document, choose a meaning, click Sign.  Web-only, no hardware, nothing
  to install.  But the people who run it could in principle sign as anyone,
  so it needs procedural controls (separated administration, append-only
  logs, trusted timestamps, possibly a public transparency log), and it is new
  software to validate.
- **B3. Re-authentication in the forge.**  *Already exists in GitLab:*
  Premium and Ultimate offer "Require user re-authentication (password or
  SAML) to approve", which GitLab's documentation presents as an electronic
  signature for Part 11.  GitHub's "Proof of Presence" (public preview,
  September 2026) does not yet cover pull request merges.  Gitea and Forgejo
  are open source, so the same feature could be contributed upstream: a
  genuine opportunity and a "contribution, not concession" story for the
  pitch.  With forge re-authentication, row 5 is met at approval; a
  server-signed record in git (or a CI job that converts the approval into a
  signed tag) still provides rows 2 to 6.  Cost: GitLab's paid tier
  (Section 5.4 of the pitch: $29 per user per month).

In Family B, trust moves from the signer's device to the server operator.
Every commercial Part 11 system works this way, so this is acceptable; it
must be managed.

#### Family C: handwritten signatures on a rendered copy

Part 11 explicitly covers "handwritten signatures executed to electronic
records" (11.70), which must be linked to the record so they cannot be
transferred.  So the lowest-technology option is:

1. CI renders the document version as a PDF with its content hash printed on
   every page;
2. the signers sign the printout by hand;
3. the scan is committed to the repository, and CI checks that the hash on
   the scan matches the document.

This "hybrid" approach (electronic record, handwritten signature) is common in
regulated work.  No infrastructure, keys or new software; works from day
one.  Clunky, slow and paper-based, but a legitimate floor, and possibly the
honest answer for Tier 3 until something better is in place.

#### Comparison

| | Two components enforced at every signing? | Provable from the evidence? | Key can be copied? | Trusted party needed? | Extra infrastructure | Web-only? |
|---|---|---|---|---|---|---|
| A1 Software key | Policy only | No | Yes | No | None | No |
| A2 Hardware token | Yes | Yes (FIDO2) | No | No | Tokens + helper | Via WebAuthn page |
| A3 Built-in TPM / Secure Enclave | Yes | Mostly not | No | No | Helper | Via WebAuthn page |
| A4 Phone passkey | Yes | Yes (WebAuthn user-verified flag) | Synced: within user's own devices | No | Web signing page | Yes |
| A5 gitsign | Only if the provider forces it | Partly (provider's login records) | No | Sigstore + identity provider | Helper (+ Sigstore) | No |
| B1 Commercial e-signature | Yes | Vendor's audit trail | n/a | Vendor | Existing account | Yes |
| B2 Self-hosted signing service | Yes | Server's logs | n/a | Institution's admins | Small web service | Yes |
| B3 Forge re-authentication | Yes | Server's logs | n/a | Forge admins | GitLab Premium today; upstream contribution for Gitea/Forgejo | Yes |
| C Handwritten + scan | Yes (ink) | Yes (physical signature) | n/a | No | None | No |

#### What "minimal" means depends on the cost being minimised

- Least infrastructure: C, or B1 if a commercial account already exists.
- Least for users to install (web-only signing): A4, B2 or B3.
- Least trust in anyone: A2, or A3 if built-in hardware is acceptable.
- Strongest evidence for an auditor: A2 with FIDO2 (PIN provable from the
  signature).

#### Implication for the pitch

The pitch's Section 8.1 should not say the design *requires* hardware
tokens.  Suggested
framing: the evidence format (signed tags on document content, trusted
timestamps, render-time signature blocks) is fixed and solves linking,
meaning, time and display; how the signer authenticates is a choice: hardware
tokens or built-in device keys for the strongest, server-free option; a
re-authenticating signing service (self-hosted, or contributed to the
open-source forges) for web-only signing; or handwritten signatures on
rendered copies as a zero-infrastructure floor.

### 6.6 Related Work: Other Git-Based Approaches to Part 11

*Searched 2026-10-22.*

**DearAuditor Open eQMS** (closest prior work).  "A GitHub-native electronic
Quality Management System baseline" by Dr. Aliaksei Tsitovich (DearAuditor,
Switzerland).  Repository: https://github.com/AliakseiT/dearauditor-qms-baseline
(created March 2026; active October 2026).  Covers ISO 9001, ISO 13485,
ISO 14971, IEC 62304, IEC 62366-1, ISO/IEC 27001 and 42001, GDPR/nFADP, with
an optional GAMP 5 / 21 CFR Part 11 overlay "for clinical-research
contexts".  GitHub issues hold CAPA, audits, risks and training; pull requests
are the approval boundary; Actions enforce policy and collect signatures;
Releases publish immutable records.  Code Apache-2.0; SOPs and templates
CC BY-SA 4.0 (commercial use allowed, share-alike); adoption free, IQ/OQ/PQ
validation packages sold separately.

Its article "Part 11 electronic signatures on pull requests" (26 August 2026,
https://qms.dearauditor.ch/articles/part-11-signatures-on-pull-requests)
reaches the same diagnosis as Section 5: a GitHub approval is "a fine
engineering control and a poor signature" (authenticated only at session
start, no second component at signing, no declared meaning, attaches to a
branch head that moves).  Its design is Family B (Section 6.5):

- each pull request declares the signature meaning, signer roles and number of
  signatures; a CI gate rejects missing or malformed declarations;
- a JSON signer registry maps GitHub accounts to named people and roles;
- a Cloudflare Worker *outside* GitHub's trust boundary intercepts approvals
  and requires a time-limited PIN ("No PIN, no signature");
- a "ceremony screen" shows meaning, role, signer and target hash;
- the worker records name, meaning, UTC time and exact commit hash as a
  "cryptographically bound attestation", published with the release under an
  evidence tag that is never moved or reused.  (The audit in Section 6.7 finds
  that, in the code at commit 6b69e20, this attestation is an unsigned JSON
  comment; the PIN is a reusable, user-chosen 6-digit code.)

It states that "Part 11 compliance is a property of an operating installation,
never of a piece of software."

*Comparison with this design.*

| | DearAuditor | This design |
|---|---|---|
| Who authenticates the signer | External server (Cloudflare Worker) checks a PIN | Recommended: signer's own device (token); server options also mapped (Section 6.5) |
| What is signed | Nothing cryptographically; an unsigned attestation records a hash of `repo:mergeCommitSHA` (see Section 6.7) | The individual document's blob |
| Where signature records live | Attached to GitHub Releases | Signed git tags in the repository |
| Forge dependence | GitHub-specific (Apps, Actions, Releases) | Forge-neutral |
| Audience | Medical device and regulated software teams | Academic research institutions |
| SOP licence | CC BY-SA 4.0 | CC0 |
| Trusted time | Not described | RFC 3161 timestamps (Section 5.4) |

**GitLab.**  Premium and Ultimate offer "Require user re-authentication
(password or SAML) to approve", documented as enabling "an electronic
signature for approvals" with reference to Part 11 (Section 5.1).  A comment
in GitHub's community discussion (below) says password entry on approval has
existed since 2019; SAML re-authentication arrived in GitLab 16.6 to 16.8.
https://docs.gitlab.com/user/project/merge_requests/approvals/settings/

**GitHub.**  Community discussion #64212 (opened August 2023) requests
"2FA/password typing as part of the approval process" for Part 11; medical
device users report the gap costs "tens of thousands of dollars a year" and
that "the only missing requirement is the e signature implementation".  On
24 September 2026 GitHub announced a public preview of "Proof of Presence":
re-authentication or MFA before high-impact actions, for Enterprise Managed
Users with Microsoft Entra ID only, with a two-hour window; pull request
merges are not yet covered (support "being built", no date).
https://github.com/orgs/community/discussions/64212 ;
https://github.blog/changelog/2026-09-24-require-proof-of-presence-for-high-impact-actions

**OpenRegulatory.**  Their article on a QMS in GitHub/GitLab (site blocked
automated access; known from a search summary only **(verify)**) reportedly
says GitHub/GitLab "e-signatures" "most likely aren't 21 CFR Part 11
compliant", while commit history suffices for EU MDR.  Their templates
mention electronic signatures only in the software-validation form.
https://openregulatory.com/quality-management-system-qms-in-github-gitlab/

**Others (weaker).**  Izymes Workzone sells "digital signature approvals" for
Bitbucket pull requests, alluding to Part 11 in an image caption without
explaining the mechanism.  Consultant articles (IntuitionLabs, TechVZero) and
a 2017 PhUSE paper ("Git with It and Version Control!") treat git as
*supporting* Part 11 controls, not as a signature system.

**Prior work cited in the pitch.**  Littrell 2020 (Kentucky), Bespalov 2021
(EQIPD) and Chen 2025 say nothing about electronic signatures (EQIPD targets
non-regulated research by design).  RCPCH treats pull request approval as
document approval under ISO 13485 and UK regulations, where Part 11 does not
apply.  GitLab's ISO 13485 page offers no signature mechanism, though its
approval-settings documentation does (above).

**Implications.**  Part 11 signatures on a git forge are an active area:
GitLab supports re-authenticated approvals; GitHub is building them; an
open-source GitHub-native QMS has a working signature service.  This design's
distinguishing contributions are: forge neutrality; signatures stored in git
as signed tags on individual document content; a server-free device-key
option; trusted timestamps; and the academic-research focus.

### 6.7 Audit of DearAuditor's Part 11 Implementation

*Audited 2026-10-22 against a local clone at commit 6b69e20 (2026-08-26) of
https://github.com/AliakseiT/dearauditor-qms-baseline.  The project is active,
so details may change.  File references are relative to the repository root.
Statements are labelled **[code]** (what the code does), **[docs]** (what its
documentation or SOPs say) or **[obs]** (our observation).  The most
consequential [code] findings were re-checked directly against the source.*

#### 6.7.1 What the project claims

- **[docs]** It does *not* claim Part 11 compliance.
  `docs/adoption/profiles.md` (line 232) and `matrices/adoption_profiles.yml`
  (line 328) say a Part 11 / Annex 11 mapping is "not asserted by the
  baseline" / "NOT asserted by the baseline".
  `matrices/gamp5_gxp_gap_analysis.yml` rates "Electronic records /
  signatures (21 CFR Part 11, EU Annex 11)" as `partial`, leaving a
  "Control-by-control Part 11 / Annex 11 mapping" to the adopter.
  `DISCLAIMER.md` makes the adopter responsible for "validating the automation
  and electronic-signature implementation".
- **[docs]** The "GAMP 5 / Part 11 overlay" is a gap-analysis matrix
  (`matrices/gamp5_gxp_gap_analysis.yml`, `status: optional_overlay`, for the
  `clinical_trial_software` profile), added in release R005.  It adds no SOPs
  or work instructions, and calls the signature ceremony a "Part 11-style …
  reference example, not a control set for the adopter's regulated system".
  IQ/OQ/PQ materials are listed as outstanding; none are in the repository.
- **[docs]** Some text claims more than the code delivers (Section 6.7.5):
  the worker's PIN page says the PIN ensures approvals "meet strict regulatory
  and FDA compliance standards"; `AGENTS.md` calls the worker a "Cloudflare
  Worker for 21 CFR Part 11 electronic signatures".

#### 6.7.2 Architecture

| Component | Role | Secrets / trust |
|---|---|---|
| "QMS BOT" GitHub App | Posts request and attestation comments, labels, releases; merges PRs | App private key, held as a repository secret *and* a Worker secret |
| "QMS SIGN" GitHub OAuth App | Identifies the signer via GitHub login | OAuth client ID and secret (Worker secrets) |
| Cloudflare Worker (`services/signature-worker/src/index.ts`, ~2,600 lines) | Signing web pages; PIN setup and check; posts the attestation comment | `SIGNATURE_STATE_SECRET` (HMAC key for 10-minute session tokens), `PIN_PEPPER`, KV store `PIN_KV` |
| GitHub Actions workflows | Merge gates (1.x), signature request and publication (2.x), training (3.2), worker deployment (4.1) | Cloudflare API token, account ID |
| Scripts | Signature policy (`scripts/resolve_signature_policy.py`), role matching, certificate PDF (`scripts/generate_part11_title_page.py`) | Run on Actions runners |

#### 6.7.3 The signing flow, step by step

1. **Declaration.**  [code] The PR body carries `Meaning of Signature`,
   `Signer Roles` and `Required Signatures`
   (`.github/pull_request_template.md`).
   For changes under `qm/` or `sops/`, the policy script forces "Approved
   Controlled Document Revision", roles "Management Representative; Quality
   Assurance Lead", and 2 signatures.  Role eligibility comes from the
   *training matrix* (`matrices/training_matrix.yml`), not the signer
   registry.  The PR author always counts as one of the signers.
2. **Review and merge, before any signature.**  [code] Once non-author
   approvals on the head commit cover the required roles, workflow 1.3 merges
   the PR with a *squash* merge.
3. **Signature request, after merge.**  [code] Workflow 2.1 runs on
   `pull_request: closed` when merged.  It computes the *target hash* as
   SHA-256 of the string `"owner/repo:<merge commit SHA>"`, and posts a
   comment with a hidden JSON block (hash, meaning, required signatures,
   signers) and a link per signer to the Worker:
   `/sign?repo=…&pr=…&signer=…&role=…`.
4. **The signer's ceremony.**  [code] The Worker's page shows the repository,
   PR, target hash, meaning, role and designated signer (not the document
   content; it links to the PR), with "Continue with GitHub".  The GitHub OAuth
   login must return the designated signer's account.  The Worker re-checks
   hash, meaning and role against the latest request comment, reads the
   signer's `full_name` and `job_title` from `matrices/signer_registry.json`,
   then asks for the PIN.
   - [obs] GitHub's OAuth flow completes silently if the user is already
     logged in to GitHub and has authorised the app before, so the first
     component is usually the existing GitHub browser session, not a re-entered
     password **(verify)**.  The page's own text says the PIN avoids having to
     "re-authenticate with GitHub for every single signature".
5. **The PIN.**  [code]
   - user-chosen, exactly 6 digits, entered twice at setup;
   - stored as PBKDF2-SHA256 (100,000 iterations, random salt, server-side
     pepper) in Cloudflare KV, keyed by GitHub user ID;
   - a *reusable* per-user credential (not per signature, not a one-time code
     or TOTP); expires after 60 days (KV time-to-live), with a warning in the
     last 7 days;
   - **no attempt counter, lockout or alert** (none in the Worker code); a
     wrong PIN simply returns "Invalid PIN.";
   - **reset needs only the GitHub login**: the verify page links to PIN setup,
     and `mode === "setup"` overwrites the stored PIN without checking the old
     one;
   - session tokens are valid for 10 minutes and are not single-use.
6. **Recording.**  [code] The Worker posts, as the GitHub App, a PR comment
   containing a JSON *attestation*: version, repository, PR number, target
   hash, meaning, role, the signer's full name and job title, GitHub login and
   user ID, `timestamp` (the Worker's own clock, `new Date().toISOString()`),
   `attestation_id` (16 random bytes), `auth_method: "GitHub OAuth App
   (identity) + QMS PIN"` and `pin_verified: true`.
   - **[code] The attestation is not signed, keyed-hashed or timestamped by
     any key.**  `attestation_id` is random, not a digest.
7. **Publication.**  [code] Workflow 2.4 runs on any comment containing an
   attestation marker.  It collects all attestation comments matching the
   hash and meaning and, once enough are present and the author has signed,
   renders `Electronic_Signature_Certificate_PR<n>.pdf` and
   `signed_attestation.json`, and publishes them as a GitHub Release tagged
   `sig-pr<n>-h<hash12>-r<NN>` at the merge commit.  Workflow 2.6 sets
   `signature/outstanding` or `signature/complete` labels; workflow 2.8
   creates the formal `QMS-*` release tag only when the release-notes PR has
   `signature/complete`.
   - **[code] Workflow 2.4 identifies attestation comments by marker text
     only** (lines 152 to 160); it does not check that the comment was posted
     by the bot.  The same pattern appears in workflows 2.2, 2.6, 2.7 and 3.2
     (per the audit; 2.4 re-checked directly).
8. **Later verification.**  [code] `tools/validate_github_qms_export.py`
   checks that required JSON fields exist and that scopes and tags match.
   There is no cryptographic signature to verify, so authenticity rests on
   GitHub's record of who posted each comment.

Other record types: QMS releases are signed over a hash of a canonical JSON
manifest (workflow 2.7), and training records over the *issue body* (workflow
3.2), i.e. issue-based records are signed via a hash of their content (our
Section 5.2, option (b)).

#### 6.7.4 Against the six rows

| Row | DearAuditor (code) | Assessment |
|---|---|---|
| 1 Identity (11.100) | Unique GitHub accounts; registry maps login to name and job title.  No identity-proofing procedure; no FDA certification letter (11.100(c)) in the repo | Uniqueness relies on GitHub; 11.100(b) and (c) left to the adopter |
| 2 Linking (11.70) | Target hash = SHA-256 of `repo:mergeCommitSHA`, recorded in an unsigned PR comment.  Signing after merge means the content cannot move after signing; stale request links are rejected | The *reference* to content is precise (commit level), but the attestation is not cryptographically bound to it: anyone able to post a comment with the marker could add a matching attestation, and the bot or Worker operator could post any attestation |
| 3 Meaning (11.50(a)(3)) | Declared in the PR body; fixed for `qm/` and `sops/`; shown at the ceremony; carried in the attestation and printed on the certificate | Good; comparable to our Approvals-table approach |
| 4 Time (11.50(a)(2)) | Worker system clock; GitHub comment time as fallback; no trusted timestamping | Server time, independent of the signer, but not independently verifiable and not portable |
| 5 Authentication (11.200, 11.300) | GitHub OAuth (often a silent session) + user-chosen 6-digit reusable PIN; no lockout or alerting; self-service reset via GitHub login; 60-day expiry | Weak against 11.200(a)(3) and 11.300(c)/(d): a stolen GitHub session can reset the PIN; 10^6 PINs with no lockout; operator with KV access and the pepper could brute-force PIN hashes offline |
| 6 Manifestation (11.50(b)) | Separate certificate PDF (name, date/time, meaning) published in a GitHub Release | Meets the visible requirement via a title-page certificate; the signed document itself is not stamped |

**Who could create or alter a signature other than the signer** [obs, from
the code]:

- anyone who can comment on the PR, by posting a marker-plus-JSON comment
  that the publication workflows would count (no author check);
- the holder of the GitHub App key or the Worker secrets (the operator), who
  can post attestations directly or mint sessions;
- anyone with the signer's GitHub session, who can reset the PIN and sign;
- anyone with triage rights, who can add the `signature/complete` label that
  gates the formal release tag.

#### 6.7.5 Inconsistencies and documented limitations

1. **SOP-001 vs code.**  SOP-001 says "The use of a user's GitHub account to
   approve a pull request under this QMS constitutes their legally binding
   electronic signature" (line 33) and "Execution of a PR approval in GitHub,
   when captured by the baseline signature automation, constitutes a legally
   binding electronic signature" (line 56).  In the code, the PR approval only
   gates the merge; the signature is the later OAuth-plus-PIN ceremony.
2. **SOP-001 overstates the evidence.**  It describes "the cryptographically
   signed `signed_attestation.json` and corresponding immutable GitHub
   Release/Sigstore attestation bundle" (line 74).  The primary path signs
   nothing.  A fallback workflow (2.5) computes a self-hash and runs Sigstore
   `cosign sign-blob`, but its upload is disabled
   (`UPLOAD_ATTESTATION_ARTIFACT: "false"`), and that path has no second
   factor.
3. **The certificate PDF** lists the random `attestation_id` under "Individual
   Signature Hash(es)" in a "Cryptographic Evidence" section.
4. **Documented race condition** (`index.ts`, around line 1074): "Two
   ceremonies submitting PINs simultaneously can both pass this check",
   producing an extra attestation; the author notes a mutex "would be the
   next-step mitigation".
5. **Validation scope.**  The tooling validation record and tooling inventory
   cover GitHub only; the Worker and Cloudflare are not listed, although the
   SOPs require validation of e-signature tooling.  No tests for the Worker.
6. **Smaller drift:** the README says OAuth uses the `read:user` scope but no
   scope is requested; the architecture doc says the Worker "validates link
   signatures" but signed links were retired; the Worker reads only the first
   100 PR comments (no pagination).

These are observations about a young, actively developed project (created
March 2026) whose author explicitly disclaims Part 11 compliance and assigns
validation to adopters.  They are not criticisms of intent; several are
straightforward to fix, and the project is open to issues and contributions.

#### 6.7.6 Comparison with this design

| Aspect | DearAuditor (as implemented) | This design (as specified) |
|---|---|---|
| Maturity | Working end to end today | Paper design; nothing built |
| What constitutes the signature | Unsigned JSON comment posted by a bot after OAuth + PIN | Cryptographic signature (signed git tag) by the signer's key, or by a server key in Family B options |
| What is bound | Commit (`repo:mergeSHA`), whole change | Individual document blob, per document |
| When signing happens | After merge | Before merge (CI gate on required signatures) |
| Authentication | GitHub session + reusable 6-digit PIN | Options (Section 6.5); strongest: FIDO2 token, PIN + touch per signature, provable from the signature |
| Time | Worker clock | RFC 3161 trusted timestamp |
| Verifiable offline / after leaving the forge | No (rests on GitHub comment metadata) | Yes (`git verify-tag`, timestamp tokens, registry history) |
| Revocation | Remove from registry; PIN expires | `valid-before` in registry + `verify-time` = TSA time |
| Forge / platform | GitHub + Cloudflare | Forge-neutral; no third-party service required |
| Signer experience | Web only: click link, GitHub login, PIN | Helper or app to install (web-only via a future WebAuthn page) |
| Issue-based records | Signed via hash of the issue body | Open decision (Section 5.2) |
| Policy automation | Meaning declaration, role coverage from training matrix, author must sign | Approvals table defines roles; CI enforces; registry authorises roles |
| Manifestation | Certificate PDF per PR | Approvals table filled in each rendered document |

#### 6.7.7 Pros and cons

**DearAuditor: strengths**

- It exists and works end to end, today, with web-only signing (no installs,
  no hardware): the lowest-friction user experience of any option considered.
- Thoughtful policy layer: a declared meaning with a CI gate; signer
  eligibility tied to the *training matrix* (a person can sign in a role only
  if trained for it, which also serves 11.10(i)); the author must sign.
- A ceremony screen showing meaning, role, signer and target hash.
- A human-readable certificate PDF as manifestation.
- Signs issue-based records (training) by hashing the issue body.
- An export tool for leaving GitHub, and immutable release bundles.
- Honest top-level disclaimers that compliance belongs to the adopter.

**DearAuditor: weaknesses (as implemented at 6b69e20)**

- No cryptographic signature: authenticity rests on GitHub's comment
  authorship and on trusting the bot and Worker operators.
- Publication workflows count marker comments without checking the author,
  so an attestation could be forged by anyone able to comment.
- Authentication is weak for 11.200/11.300: often-silent OAuth plus a
  reusable 6-digit PIN with no lockout, resettable with only the GitHub
  login.
- Untrusted server time; no trusted timestamping.
- Signing after merge: content is on `main` before it is signed (the formal
  release tag is gated, but the branch is not).
- Commit-level binding (one signature covers the whole change).
- Tied to GitHub and Cloudflare; signatures are not verifiable after
  migration except via exported metadata.
- Docs and SOPs claim more than the code delivers; the Worker is outside the
  validation inventory.

**This design: strengths**

- Real cryptographic signatures, per document, stored in git and verifiable
  by anyone, offline, after any migration.
- Forge-neutral; no required third-party service.
- Trusted timestamps and clean revocation using standard OpenSSH features.
- With FIDO2 tokens, authentication at each signing is enforced and provable
  from the signature, and no server operator can sign as someone else.
- Signing before merge, enforced by CI.

**This design: weaknesses**

- Not built: every component (helper, CI verifier, render step, PIN-flag
  check) is still to be written and validated.
- Higher friction: signers install a helper (or app) and, in the strongest
  option, carry a token; web-only signing awaits a WebAuthn page or a Family B
  service.
- Token logistics and cost (issuance, loss, replacement).
- Open decisions remain (issue-based records, effective date, authentication
  options).
- Verification depends on CI code that must itself be validated.

#### 6.7.8 Lessons and opportunities

*Adopt from DearAuditor:*

1. Tie signing eligibility to the training matrix, not just the signer
   registry.
2. A CI gate on the declared meaning and required roles (our Approvals table
   already plays this part; DearAuditor's PR-body declaration is an
   alternative for non-document records).
3. A ceremony screen showing exactly what is being signed.
4. Signing issue-based records via a hash of their content (Section 5.2,
   option (b)), as DearAuditor does for training records.
5. An export tool and documented migration path.

*Avoid:*

1. Counting signatures by marker text without verifying who created them;
   in this design, CI verifies a cryptographic signature against the registry.
2. Unsigned attestations; a server, if used (Family B), should sign its record
   with its own key, timestamped, so it is verifiable later.
3. Reusable short PINs without lockout, and resets that need only a session.
4. Signing after merge.
5. Documentation that claims more than the implementation provides.

*Opportunity.*  Both projects are open source and share the same diagnosis.
DearAuditor's web ceremony and policy layer could be combined with this
design's evidence format: for example, its Worker could produce a signed git
tag on each document blob (Family B2), or replace the PIN with a WebAuthn
passkey or security-key assertion (Family A4), with RFC 3161 timestamps.
Contributing such changes upstream, or collaborating, may be more valuable
than building a parallel implementation.

## 7. Design

### 7.1 Three independent dimensions

The design involves three separate choices, which combine:

1. **How the signer proves who they are** (where the key comes from): a
   software SSH key with a passphrase, a hardware token, or gitsign.  This is
   the decision that matters most for Part 11 (Section 7.2).
2. **What form the signature takes**: a native signed git tag, or a detached
   signature file (Section 7.3).
3. **What the signer uses**: a command-line helper, a desktop app, or a web
   page (Section 7.5).

Not every combination works (for example, gitsign signs git objects, so
detached signatures would need a different Sigstore tool).

### 7.2 Signer identity options

**Option 1: software SSH key with a passphrase.**  Each signer generates an
ordinary SSH key on their laptop, protected by a passphrase.  Free and easy.
The key plus passphrase is close to Part 11's own example ("an identification
code and password").  Weaknesses:

- the organization cannot verify a passphrase is used at all: it is set on
  the user's machine, can be weak or absent, and can be removed later with
  `ssh-keygen -p`; signatures look identical either way;
- `ssh-agent` normally caches the unlocked key, so later signings are silent;
  the helper can bypass the agent, but nothing enforces that;
- the key is a file and can be copied (backups, synced folders, malware,
  laptop administrators); a copied key plus a keylogged passphrase lets one
  person sign as another (11.200(a)(3));
- passphrase management (11.300) is outside the organization's control.

**Option 2: hardware token.**  The private key is generated inside a USB or
NFC security key (e.g. YubiKey, Nitrokey) or smart card and cannot be copied
out.  The device signs, and can require a PIN (and a touch) for *every*
signature: OpenPGP cards have a "force signature PIN" setting; FIDO2-backed
SSH keys have a "verify-required" option.

- Two components at every signing: the token (have) and the PIN (know).
- Misuse needs the token *and* the PIN; a forge administrator cannot sign as
  someone else, because the key is not on any server.
- **Provable per-signing authentication (FIDO2 keys only):** FIDO2
  security-key signatures (`ed25519-sk`, `ecdsa-sk`) record flags showing
  that the user was present (touch) and verified (PIN).  A key generated
  with `-O verify-required` makes the token demand the PIN for every
  signature.  *Correction (2026-10-22):* in OpenSSH 9.6 the allowed-signers
  file does **not** accept a `verify-required` option (only `cert-authority`,
  `namespaces`, `valid-after`, `valid-before`), so `ssh-keygen -Y verify`
  will not by itself reject a signature without the PIN flag.  CI must read
  the flag from the signature directly (see Section 5.5) **(verify whether
  later OpenSSH versions add this)**.  OpenPGP cards' "force signature PIN"
  is enforced by the card but leaves no evidence in the signature.
- Works offline and with any forge.
- Costs: roughly $25–80 per token **(verify)**; token issuance, loss and
  revocation; command-line setup is a hurdle for non-technical staff; the
  signature carries only the signer's own clock time.

**Option 3: gitsign (Sigstore).**
[gitsign](https://github.com/sigstore/gitsign) does "keyless" signing.  At
signing, a browser opens for a login through an OIDC identity provider;
Sigstore's certificate authority (Fulcio) issues a certificate valid for about
10 minutes that binds a temporary key to the verified email identity; the tag
is signed; the signature is recorded in the Rekor transparency log with a
timestamp.  From the README (checked 2026-10-22):

- signs tags as well as commits;
- self-hosted Sigstore instances are supported;
- an optional credential cache means one login per certificate lifetime
  (the helper should leave it off);
- `git verify-tag` warns that it "does not verify cert claims", so CI needs
  `gitsign verify` to confirm *who* signed;
- GitHub does not show gitsign signatures as Verified;
- on the public instance, log entries contain the certificate, which "may
  include user emails or repo identifiers".

Strengths: no keys to manage, identity from the institution's existing login,
and a trusted timestamp.  Weakness for 11.200: if the browser already has a
single-sign-on session, the login can complete silently, so re-authentication
at each signing depends on the identity provider being configured to force a
fresh login.

**Comparison.**

| | Software key + passphrase | Hardware token + PIN | gitsign + SSO |
|---|---|---|---|
| Cost and setup | Free, easiest | ~$25–80/person; token issuance | Free; depends on SSO |
| Per-signing authentication | Policy only | Enforced and provable | Only if SSO forces it |
| Key can be copied | Yes | No | No (temporary keys) |
| Trusted timestamp | No | No | Yes (Rekor) |
| Third-party dependency | None | None | Sigstore (or self-host) |

**Recommendation.**  The hardware token is the only option that *guarantees*
per-signing authentication independently of the forge, the identity provider
or any outside service, and that lets an auditor verify it from the
signature.  It is the recommended minimal design.  Note that Part 11 does
not require a token: the industry-standard way to meet 11.200 is re-entering
a username and password at a trusted server at the moment of signing
(Section 6.4).  The token is *stronger* than that norm (possession plus
knowledge, no trusted server, works offline), not the minimum the regulation
demands, and the pitch should not imply that anything less is
non-compliant.  The software key is a
lower-cost alternative an institution may accept under a risk-based approach
(e.g. for records not submitted to regulators).  gitsign is an alternative
for institutions whose single sign-on can force re-authentication.

### 7.3 Signature form

**Native signed tag** (recommended): verified with standard `git verify-tag`;
needs the signed object in a local repository (Section 7.4).

**Detached signature**: SSH keys (including hardware-token keys) can sign
arbitrary data with `ssh-keygen -Y sign`.  The helper downloads the document
through the forge's API, computes its git blob hash locally, signs a short
statement containing the hash, document, signer and meaning, and uploads the
signature to the pull request, where a CI bot commits it.  No git needed on
the signer's machine, and the signature still binds to exact content.  Costs:
not a native git object (CI verifies with `ssh-keygen -Y verify`), and the
bot is one more component to validate.  This is the stepping stone to
web-based signing (Section 7.5).

### 7.4 Signers do not clone the repository

Creating a native signed tag requires the signed object in a local
repository.  The helper handles this invisibly:

1. create a temporary empty repository;
2. fetch only the pull request's latest commit, with no history (a one-commit
   shallow fetch, optionally a partial fetch of just the one file).  Forges
   expose pull requests under predictable names: GitHub `refs/pull/42/head`,
   GitLab `refs/merge-requests/42/head`, Gitea and Forgejo
   `refs/pull/42/head`;
3. show the signer what they are about to sign;
4. create the signed tag, push only the tag, delete the temporary directory.

### 7.5 Signer interface

1. **Command-line helper** (`qms-sign approve 42`): minimal; recommended for
   the first implementation.
2. **Desktop app** with a "Sign this pull request" button doing the same: no
   command line, still installed locally.
3. **Web page using WebAuthn**, the browser standard behind passkeys:
   browsers can already ask a hardware token to sign data with PIN and touch.
   A page could show the document and have the token sign its content hash.
   Fully web-based, as strong as Option 2, but produces a detached signature
   (stored by a bot) and is a new component to validate.  Roadmap item.
4. **Server-side signing service** (not recommended for the core design): the
   server re-authenticates the user (forced re-login) and applies the
   signature on their behalf.  Easiest for users, and in fact the
   conventional approach: commercial Part 11 services such as DocuSign and
   Adobe Acrobat Sign work this way (Section 6.4).  But whoever runs the
   server could in principle sign as anyone (11.200(a)(3)).  The market
   accepts that risk when the operator is an independent, audited third
   party; an institution running its own service would have to address the
   administrator problem itself, and it adds infrastructure to validate.  For
   an open, self-hostable, minimal design, hardware tokens avoid the need to
   trust any server.  Using an existing validated commercial service for the
   signing step is, however, a legitimate interim path (Section 6.4).

Signing cannot currently be done purely in the forge's web interface: commits
made in a web editor are signed by the *forge's* key, which proves the forge
made the commit, not that the user approved it.

### 7.6 Components

1. **Signed tags on document blobs**, one per signature (Section 6.2).
2. **Signer keys on hardware tokens**, PIN and touch required per signature
   (Section 7.2).
3. **A signer registry under document control**: an `allowed_signers` file
   (SSH) or keyring mapping each key to a verified person and legal name,
   changed only by approved pull request, with the identity check recorded at
   issuance (11.100(b)).  Revoking a key is a commit; earlier signatures stay
   verifiable against the registry as it stood when they were made.
4. **A trusted timestamp** for each signature (row 4, to analyse): an RFC 3161
   timestamping authority (token stored with the tag, e.g. as a `git note`),
   or gitsign's transparency log.
5. **CI verification**: checks each signature against the registry, the
   message fields, the timestamp, and that the signed blob matches the
   document in the pull request and later on `main`; blocks merging until the
   required signatures are present and valid.
6. **Rendering**: the export step prints a signature block (printed name, date
   and time, meaning) into every rendered copy (11.50(b)); CI can also
   generate a human-readable approvals file from the verified tags
   (Section 6.1).
7. **Protected tags** so ordinary users cannot delete signatures.
8. **An electronic-signature SOP**: what each meaning signifies; key issuance,
   revocation and loss; training; and the one-time certification letter to
   FDA (11.100(c)).

## 8. Workflows

### 8.1 Paul Edits, Alice and Bob Approve

`qms-sign` is a hypothetical helper to be written.

**Same under all options (browser only).**

1. Paul opens `SOP-002.md` in the forge's web editor (or locally), edits it on
   a new branch, and opens pull request 42, requesting Alice and Bob as
   reviewers.
2. CI checks formatting and renders a preview PDF.
3. Alice and Bob read the line-by-line diff in the browser, comment, and ask
   for changes; Paul pushes fixes.  The discussion is recorded with the pull
   request.

**Signing with a hardware token.**  One-time setup per signer (with QA):
install git and the helper; generate a key on the token; QA verifies identity
and adds the public key and legal name to the registry by pull request.  Then:

1. Alice runs `qms-sign approve 42`.
2. The helper fetches pull request 42 into a temporary repository and shows:
   ```
   Document: SOP-002 Document and Records Control, Rev 4
   Content:  blob 3f9c2a…
   Meaning:  Approval
   Sign as Alice Smith? [y/N]
   ```
3. The token asks for her PIN, then waits for a touch.
4. The helper pushes the signed tag.  The pull request shows "Signatures: 1 of
   2".
5. Bob does the same; CI verifies both; the check turns green; the pull
   request can merge.  The forge's own "Approve" button becomes optional.

If Paul pushes a change after Alice signs, the document's content hash
changes, her signature no longer matches, and she must sign again.

**Signing with gitsign.**  Setup: install git, gitsign and the helper; the
registry maps institutional emails to legal names.  At step 3, a browser
opens to the institution's single-sign-on page for password and MFA (only
reliably if IT forces a fresh login); the signature is recorded in the
transparency log with a timestamp.  Otherwise the same.

**Who needs this.**  Only people whose approval is a regulated signature (QA,
document owners) need tokens and the helper.  Everyone else reviews in the
browser.

### 8.2 Worked Example: TMF Document Review Without a Hardware Token

*Added 2026-10-24.  A companion walkthrough with a hardware token is to
follow.*

**The scenario (typical, non-Part 11 workflow).**

1. A document review of the TMF (trial master file) is initiated.
2. The review takes place in a forge issue.
3. The review determines that a TMF document needs modifying.
4. The modification is made and a pull request is opened.
5. The reviewer and the QA representative approve the pull request.
6. The pull request is merged.
7. The review issue is closed.

**Authentication method used here.**  Signer-held *software* SSH keys with a
passphrase (option A1, Section 6.5): it fits the evidence format exactly and
needs no new infrastructure, but it is the weakest option for Part 11 (see
"Weak point" below).  The main no-token alternative, GitLab's
re-authentication on approval (option B3), is sketched at the end.

#### 8.2.1 Classify the records first

Before changing the workflow, the electronic-signature SOP classifies each
record, as FDA recommends (Section 3.1):

| Item | Part 11 record? | Why |
|---|---|---|
| The TMF document being modified | Yes | An essential document kept electronically in place of paper |
| The review issue (discussion, working notes) | No: a working tool | Not the record of reference |
| The review's outcome (scope, findings, conclusion, sign-off) | Yes, as a snapshot of the issue at closure | GCP expects documented TMF oversight; the snapshot is the record of reference, and a certified copy under the 2024 Q&A's Q3 (Sections 3.2, 5.2.1) |
| The pull request discussion | No: a working tool, *provided* the reason for change and the approvals are captured in git | The merge commit carries the reason for change; signatures are tags (Section 5.2.1, "Pull requests").  If an SOP requires review comments to be retained, snapshot the pull request at merge instead |

This gives **two signature points**:

1. approval of the TMF document revision, signed by the author, the reviewer
   (in the "Approver" role) and the QA representative, as listed in the
   document's Approvals table;
2. closure of the review, signed by the reviewer (and QA, if the SOP
   requires it) on the snapshot.

#### 8.2.2 One-time setup (invisible during the workflow)

- **Signer registry:** each signer's public key and legal name, added by an
  approved pull request after identity verification (e.g. government ID, or
  institutional login with MFA; 2024 Q&A, Q26).
- **Signing keys:** each signer generates a passphrase-protected SSH key; the
  helper is configured never to use `ssh-agent`, so the passphrase is asked
  for at every signing.
- **Role eligibility** from the training matrix: a person can sign as QA
  representative only if trained for that role.
- **Forge configuration:** `main` protected; merging requires a passing
  "signatures" CI check; signature tags protected; MFA on accounts; access
  lists reviewed periodically.
- **A timestamping authority** configured for RFC 3161 timestamps.
- **The electronic-signature SOP** defines the meanings, the signature points
  per record type, and the record classification above.  The institution
  sends one letter of non-repudiation to FDA (2024 Q&A, Q29).
- **Agreements** with the forge provider and the timestamping authority as IT
  service providers (2024 Q&A, Q17).

#### 8.2.3 The workflow, step by step

**Steps 1 and 2: the review is initiated and carried out in an issue.**

- *Typical:* someone opens an issue; discussion follows.
- *Part 11:* the issue is opened from a **"TMF Document Review" issue
  template** with structured fields (scope, documents in scope, reviewer,
  criteria, findings, conclusion).  The structure matters because the closure
  snapshot must contain everything the review record requires (Q3), so
  findings must be recorded in a predictable place.  The reviewer records
  findings in those fields or as comments; the forge records who wrote what
  and when.  The issue remains a working tool.  An independent event log
  (Section 5.4) is optional, since audit trails are under FDA's enforcement
  discretion, but recommended for clinical records given Q12.

**Steps 3 and 4: a modification is needed; the change is made and a pull
request opened.**

- *Typical:* Paul edits the document and opens a pull request.
- *Part 11:* the same edit, with three additions:
  - the document is **text-based** (markdown), so reviewers can see exactly
    what changed;
  - Paul increments the **Revision** in the Document Control table and
    leaves the **Approvals table blank** (Section 5.3.1);
  - the pull request template links the review issue and records the
    **reason for the change** (Q12 asks for reasons).
- CI checks formatting, that the Revision was incremented and the Approvals
  table is blank, and renders a preview PDF.

**Step 5: the reviewer and QA representative approve.**  This is where the
workflow changes most.

- *Typical:* each clicks "Approve".
- *Part 11:* each signer signs, Paul included (the Approvals table requires an
  Author signature):
  1. Paul, the reviewer and QA each run `qms-sign approve 42`.
  2. The helper fetches the pull request's content into a temporary
     directory and shows:
     ```
     Document: TMF-xxx Monitoring Plan, Rev 5
     Content:  blob 3f9c2a…
     Role:     Approver (Approval: "I approve this document for use.")
     Sign as Jane Reviewer? [y/N]
     ```
  3. The signer enters their key passphrase.
  4. The helper creates a signed tag on the document's blob, requests an
     RFC 3161 timestamp for it, and pushes both.
- CI verifies: each signature against the registry as of its timestamp; each
  signer's authorisation for their role (registry and training matrix);
  separation of duties (Approver and QA Representative are not the Author);
  a valid signature for every role in the Approvals table; and that each
  signed blob matches the document in the pull request.  The check shows
  "Signatures: 3 of 3".
- The forge's "Approve" click can remain as a convenience, but it is not the
  signature.
- If Paul pushes another change after anyone signs, that signature no longer
  matches the new content; CI fails until the signer signs again.

**Step 6: the pull request is merged.**

- *Typical:* someone clicks Merge.
- *Part 11:* merging is possible only once the signatures check passes.  The
  merge commit message is generated from the pull request template and
  carries the reason for change, the pull request number and the linked
  review issue, so the change record lives in git (Section 5.2.1); CI fails
  the merge if the reason-for-change section is missing.  After merging, CI:
  - confirms that the document's content on `main` matches the signed blobs
    (true for any merge method);
  - timestamps the merge commit (Q14: git's own commit dates come from users'
    computers);
  - renders the controlled PDF with the Approvals table filled from the
    verified signatures (printed name, UTC date and time, meaning) and the
    verification details;
  - publishes it where staff read controlled documents.

**Step 7: the review issue is closed.**  Closing becomes the second signature
point.

1. The reviewer triggers the closure step (e.g. a "ready for closure" label).
2. CI generates a snapshot of the issue (template fields, every comment with
   its author and time, status changes, the linked pull request and signed
   document revision) and commits it, with its own Approvals table (Reviewer,
   plus QA if required), in a pull request, e.g. to
   `records/tmf-reviews/REV-2026-012/closure.md`.
3. The reviewer (and QA) sign the snapshot exactly as in step 5.
4. Once the signatures check passes, the snapshot is merged and rendered;
   *then* the issue is closed.

Anything added to the issue afterwards is not covered, which is correct: the
snapshot is what was signed.  The snapshot step is a validated process (Q3).

#### 8.2.4 What changes for each person

| Person | Typical | Part 11 version |
|---|---|---|
| Paul (author) | Edit, open pull request | Same, plus: text-based edit, Revision bump, reason for change, sign as Author |
| Reviewer | Comment, click Approve, close issue | Use the template; sign the document revision (one command and a passphrase); sign the closure snapshot |
| QA representative | Click Approve | Sign the document revision, and the closure snapshot if required |
| Everyone else | — | No change |

#### 8.2.5 How each requirement is met, and the weak point

| Requirement | How it is met | Weakness without a token |
|---|---|---|
| Identity (11.100) | Registry maps each key to a verified person | — |
| Linking (11.70) | Signed tags on the document blob and the snapshot blob | — |
| Meaning (11.50(a)(3)) | Role and meaning inside the signed tag, from the Approvals table | — |
| Time (11.50(a)(2)) | RFC 3161 timestamp on each signature; merges timestamped too | — |
| Display (11.50(b)) | Approvals table filled in the rendered PDF | — |
| Authentication (11.200, 11.300) | Key (identification) plus passphrase (password), prompted at each signing | **The weak point.**  The passphrase cannot be enforced or proven: a user could remove it or use `ssh-agent`, and the key file can be copied.  It meets 11.200 by policy, not by design |

Mitigations for the weak point: SOP rules and training; periodic attestation
that keys are passphrase-protected; keys stored in the operating system's
keychain.  It is arguably no weaker than a username and password, but an
auditor cannot verify it from the signature (compare Section 5.5).

#### 8.2.6 Alternative without a token: GitLab re-authentication on approval

*Expanded 2026-10-24.  API details checked against GitLab's merge request
approvals API documentation
(https://docs.gitlab.com/api/merge_request_approvals/) and audit event types
(https://docs.gitlab.com/user/compliance/audit_event_types).*

**What changes for signers: no script.**  With the project setting
`require_reauthentication_to_approve` enabled (GitLab Premium or Ultimate;
the API field was introduced in GitLab 17.1, replacing the deprecated
`require_password_to_approve`), the reviewer and QA open the merge request,
read the change, and click **Approve**.  GitLab then asks for their password,
or sends them to the institution's single-sign-on login, before recording
the approval.  This is authentication at the moment of signing (rows 1 and
5), enforced by the server, much like DocuSign's Part 11 mode (Section 6.4).
Nothing to install; no command line.

**What GitLab's approval does not provide on its own.**

| Row | GitLab's approval on its own |
|---|---|
| 2 Linking | Tied to the merge request, not cryptographically to content; held in GitLab's database.  `reset_approvals_on_push` stops it carrying over to new content, but that is a setting, not proof |
| 3 Meaning | None: an approval is just "approved" |
| 4 Time | Server time (`approved_at`), in GitLab's database only |
| 6 Display | Nothing appears on the document |

**What replaces `qms-sign`: an attestation service.**  A small automated
service (a CI job run before merge, or a bot driven by GitLab webhooks) does
on the server, on the signers' behalf, what `qms-sign` did on their
machines.  Using GitLab's API:

1. **Confirms re-authentication was required:** reads
   `require_reauthentication_to_approve: true` from
   `GET /projects/:id/approvals` and records that it was on.
2. **Derives the meaning:** creates approval rules named after the
   Approvals-table roles (e.g. an "Approver" rule and a "QA Representative"
   rule, each limited to eligible people), then reads
   `GET /projects/:id/merge_requests/:merge_request_iid/approval_state`,
   whose `rules` array lists, per rule, which users approved (`approved_by`).
   The rule a person's approval satisfied becomes the signature's meaning.
3. **Records the time:** each approval's `approved_at` ("Timestamp of when
   the user approved the merge request") from
   `GET /projects/:id/merge_requests/:merge_request_iid/approvals`.
4. **Creates a signed tag on the document's blob** recording signer,
   meaning, time, merge request number and "re-authenticated: yes", signed
   with the **service's own key**, and obtains an RFC 3161 timestamp for it.

Everything downstream is unchanged: CI verification, the merge gate,
render-time Approvals tables, issue snapshots (which are also merge requests,
so they are signed the same way) and portability.

**What is given up.**

- *Whose key signs.*  With `qms-sign`, the signer's own key signs: the evidence
  says *Alice* approved this content.  With the attestation service, the
  evidence says *GitLab reported that Alice re-authenticated and approved
  this content, and the service attests to it*.  This is the Family B model
  (Section 6.5): anyone controlling GitLab administration or the service's
  signing key could produce a false record.  Managed by separating who
  administers GitLab from who controls the signing key, and optionally by an
  independent event log (Section 5.4).
- *Cost and lock-in.*  Requires GitLab's paid tier (Premium, $29 per user per
  month as listed on 2026-10-22; pitch Section 5.4), on gitlab.com or
  self-managed, and gives up forge neutrality for the authentication step.
- *Less direct timing evidence.*  The service runs after the approval, so its
  RFC 3161 timestamp proves the record existed "no later than" when it ran;
  the approval time itself is GitLab's word.  Running the service promptly
  (from webhooks) keeps the gap small.

**Three details to settle.**

1. **The author's signature.**  obs-qms's Approvals table includes an Author
   row.  GitLab can prevent authors approving their own merge requests
   (`merge_requests_author_approval`, "If `true`, authors can self-approve
   their own merge requests").  Either allow author approval only for an
   "Author" rule, with CI enforcing that the author's approval counts only as
   Authorship; or decide that submitting the merge request is not a signing
   event and drop the Author signature.  The first keeps the obs-qms tables as
   they are.
2. **The approval audit event is not stored by default.**  GitLab's audit
   event for a merge request approval, `merge_request_approval_operation`, is
   documented as *not saved to the database*: it is available only through
   audit event *streaming*.  Unless GitLab's audit events are streamed to an
   outside log, GitLab's own audit log keeps no record of approvals.  A
   further argument for the independent event log in this variant.  Which
   GitLab tier includes audit event streaming **(verify)**.
3. **`reset_approvals_on_push` must be on** ("If `true`, approvals are reset
   on push"), and the service should check that each approval was given on
   the same head commit whose blob it signs.

**Comparison of the two no-token options.**

| | Software keys + `qms-sign` (Section 8.2) | GitLab re-authentication + attestation service |
|---|---|---|
| What signers do | Run a command, enter a passphrase | Click Approve, enter password or SSO |
| Authentication at signing | Policy only (cannot be enforced or proven) | Enforced by the server |
| Who signs the evidence | The signer's own key | The service's key, on GitLab's word |
| Trust required | In each signer's key hygiene | In GitLab's administrators and the service's key holders |
| Forge | Any | GitLab Premium or Ultimate only |

On GitHub, Gitea or Forgejo nothing re-prompts at approval today (GitHub's
"Proof of Presence" preview does not yet cover merges; Section 6.6), which
leaves software keys, a self-hosted signing service, or handwritten
signatures on rendered copies (Section 6.5).

**Open question:** for the no-token case, should the design default to
software keys (forge-neutral; authentication rests on policy) or GitLab
re-authentication with an attestation service (stronger and web-only;
requires GitLab's paid tier and trust in the server)?

## 9. Open Questions and Items to Verify

- Section 6.5: platform-authenticator tools (Secretive, TPM-backed SSH
  agents, Windows Hello with OpenSSH) and whether any record user
  verification in the signature; regulatory view of biometric unlock
  (11.200(b)).  (Resolved: GitLab Premium re-prompts on approval; see
  Section 5.1.)
- Row 6: where rendered copies are published; whether CI signs PDFs; SOP
  wording designating the rendered copy as the human-readable form.
- Row 5: FIDO2 vs OpenPGP tokens (FIDO2 recommended); PIN-retry counts;
  whether gitsign can force fresh login (`prompt=login`/`max_age=0`).
- Row 4 choices: which TSA; token storage (note, tag or file); timestamp
  merges on `main` too?  Verify free TSA terms of use, git-notes display and
  protection on forges, GitHub events retention, Sigstore timestamp service,
  OpenTimestamps git integration.
- Issue-based records: snapshot format; signature points per record type;
  which issue records need Part 11 signatures under the predicate rules
  (Section 5.2.1).
- Effective date: set before signing (a) or kept out of the file and filled
  at render time (b) (Section 5.3.1).
- Whether GitLab stores the approval-rule name with each approval.
- Read FDA inspection programmes 7348.810 and 7348.811, the 2013 eSource
  guidance, CPG Sec. 130.300 and ICH E6(R3) (all in `refs/`; Section 3.2);
  check how the 2025 Computer Software Assurance guidance treats Part 11.
- Whether FDA accepts a hardware token plus PIN as "two distinct
  identification components" (regulatory judgment; Part 11's example is an
  identification code and password).
- No-token default (Section 8.2.6): software keys or GitLab
  re-authentication with an attestation service?  If GitLab: how the Author
  signature is handled; which tier includes audit event streaming.
- Administrator impersonation on GitLab and GitHub Enterprise Server.
- DearAuditor (Section 6.7): whether GitHub's OAuth step completes silently
  for previously authorised users (assumed); re-check findings against later
  commits; consider contacting the author about collaboration.
- GitHub "Proof of Presence": whether and when it extends to pull request
  merges and approvals, and whether the two-hour window can be shortened.
- How the author's CorticoMetrics GitLab QMS handled signatures for the
  510(k) (first-hand evidence for Sections 6.6 and pitch 8.1).
- Each forge's default for discarding stale approvals.
- Format of the FIDO2 flags in SSH signatures (for the CI check, Section
  5.5); whether newer OpenSSH versions accept `verify-required` in the
  allowed-signers file.
- Current forge support for SHA-256 repositories.
- Hardware token prices.
- Whether to offer the software-key and gitsign options as site choices.

## 10. References

- FDA, *Guidance for Industry: Part 11, Electronic Records; Electronic
  Signatures — Scope and Application* (August 2003):
  https://www.fda.gov/regulatory-information/search-fda-guidance-documents/part-11-electronic-records-electronic-signatures-scope-and-application
- FDA, *Electronic Systems, Electronic Records, and Electronic Signatures in
  Clinical Investigations: Questions and Answers* (October 2024):
  https://www.fda.gov/media/166215/download ; Federal Register notice:
  https://www.govinfo.gov/content/pkg/FR-2024-10-02/html/2024-22562.htm
- Local copies of these and the other sources cited are in `refs/` (PDFs
  named by citation key; web snapshots prefixed `web-` or `commentary-`).
- 21 CFR Part 11, current eCFR text:
  https://www.ecfr.gov/current/title-21/chapter-I/subchapter-A/part-11
- gitsign: https://github.com/sigstore/gitsign
- Sigstore: https://www.sigstore.dev/
- RCPCH QMS (a live git-native ISO 13485 QMS):
  https://growth.rcpch.ac.uk/safety/qms/
