# An Open-Source Quality Management System

## 1. Executive Summary
- todo

## 2. The Problem

### 2.1 The Reproducibility Crisis

Academia is struggling with a reproducibility crisis.  Published estimates of
irreproducibility range from 51% [@hartshorne2012tracking] to 89%
[@begley2012raise] and it is estimated that irreproducible preclinical research
wastes approximately 28 billion dollars a year in the US alone
[@freedman2015economics].

Many of the systemic causes of irreproducibility can ultimately be traced to an
underlying lack of a standards and best practices framework
[@freedman2015economics; @global2013case] or to poor data management
[@soundararajan2023data].  Additionally, while academia has peer review for
*results*, it rarely peer reviews *process*.

### 2.2 The Translation Gap

Furthermore, translating validated and reproducible results into the clinic is
a daunting and difficult task, known as "the valley of death"
[@coller2009traversing].

Academic institutions lack the experience and infrastructure needed to produce
regulated products, or evidence supporting them, in a regulatory-compliant
manner [@coller2009traversing; @stamler2003].

Data are assessed for fitness for use and reliability before they can inform a
regulatory decision, and protocols and analysis plans are expected to be
finalized before analyses are conducted [@fda2023rwe].  Consequently, data
originating in academia which have not been generated under prospectively
defined and documented procedures cannot serve as the primary basis for a
determination of substantial evidence [@cfr314.126].  At best they can provide
corroborative support, and only where they are "carefully conducted and
documented". Reports lacking the details that permit scientific evaluation are
not considered at all [@cfr314.126].

### 2.3 The Shared Root Cause

The reproducibility crisis and the translation gap are usually treated as
separate problems, but they share a root cause.  Reproducibility is a question
of *internal repeatability*: can the work be repeated, by the same lab or
another, and produce the same result?  Translatability is a question of
*external acceptability*: can someone outside the lab, such as a sponsor or a
regulator, trust how the work was done well enough to rely on it?  Both depend
on research being conducted under defined, documented and controlled
processes.

A lack of consistent research quality systems is one of the systemic causes of
irreproducibility, and there are few standards for quality management in life
science research [@global2013case].  Standards are expected to make research
outcomes "credible, reproducible, and translatable" alike [@global2013case],
and the FDA encourages sponsors to take a risk-based quality management
approach to study oversight [@fda2023rwe].

Therefore one set of controls can address both the reproducibility crisis and
the translation gap.  Standard quality management processes such as document
control, versioning, risk management, corrective and preventive action (CAPA),
and change control make research repeatable inside the lab, and they produce
the documented record that a sponsor or regulator needs.

### 2.4 The Cost Barrier

Even where academic institutions recognize the need for a quality system, the
cost of establishing one is often prohibitive.  Historically, academia has not
had dedicated quality assurance personnel and has had difficulty funding these
positions [@adamo2014options].  Academic laboratories face a "lack of funding
for compliance costs" and high staff turnover due to a dependence on students
as temporary personnel [@timoteo2021digital; @littrell2020costs].  As a
result, the cost of implementing quality management is often a deterrent
[@littrell2020costs].  The University of Kentucky estimates that building its
GLP-compliant infrastructure cost $623,000 over three years, nearly half of
which went to gap analyses, external consulting and training
[@littrell2020costs].

Commercial electronic QMS (eQMS) software adds to these costs.  Vendors rarely
publish prices, but licenses typically run to tens of thousands of dollars a
year even for a small team, and the software arrives as a largely empty,
configurable platform.  The SOPs, forms and workflows that make it a quality
system must still be written, configured and validated, usually by consultants
at additional cost.

However, investment in quality is not wasted.  At the University of Kentucky,
industry-funded research more than doubled after the quality system was
established, and annual maintenance fell to about 9% of the initial cost
[@littrell2020costs].  But the investment comes up front, and few academic labs
can absorb it.  Quality systems therefore remain largely confined to industry
and a small number of well-funded academic facilities.

## 3. The Solution

We propose a free, lightweight, open-source quality management system for
academic research, built on git, the version-control system researchers already
use for code.  Because the controls that make research reproducible are the same
controls that make it submission-ready, a single QMS can address both the
reproducibility crisis and the translation gap.

## 4. The Benefits of an Open-Source QMS

An open-source QMS removes the licensing costs and also changes how the QMS
is built, maintained, and trusted.

### 4.1 Eliminating Duplicated Effort

Today, an institution that needs a QMS largely builds its own.  Each one
commissions its own gap analysis, engages its own consultants, and writes its
own SOPs, forms and workflows.  At the University of Kentucky, nearly half of
the initial cost of its GLP-compliant infrastructure went to gap analyses,
external consulting and training [@littrell2020costs], and every other
institution must pay for the same work.  Yet the result is largely the same
from one site to the next: the regulations being met are the same, and so are
most of the controls needed to meet them.  The cost of building a QMS is paid
many times over.

Commercial eQMS vendors monetize this duplication.  As described in Section 2.4,
each customer pays for a largely empty platform and then pays again to have it
filled with SOPs, forms and workflows much like those every other customer has
already paid for.

Sharing what has already been built inverts this paradigm.  The University of
Kentucky's Good Research Practice Resource Center, for example, provides
templates for building a quality management system through consultation and
training with the researchers it supports [@littrell2020costs].  An
open-source QMS extends that model beyond a single institution.  The core is
written once, maintained collectively, and adapted locally, so each new site
starts from a working system rather than a blank page.

### 4.2 Best Practices Become Reviewable and Contestable

Today, the knowledge of how to interpret regulations and turn them into working
controls is largely tacit.  It lives in the heads of experienced quality staff
and in the files of individual institutions, and it is most often obtained by
hiring consultants.  At the University of Kentucky, the GLP implementation
relied on "specialized external consultants who have regulatory expertise"
[@littrell2020costs].  The resulting interpretations are rarely published, so
they cannot be compared, cited, or challenged.

A public repository changes this.  Every SOP, and every interpretation it
embodies, is visible to anyone.  Each version is recorded, so a site can cite
exactly which version it adopted.  Anyone can raise a concern or propose an
improvement, and the discussion is recorded alongside the change it led to.
Interpretations that are wrong or outdated can be challenged in the open
rather than repeated in private.

This is peer review applied to *process*, which Section 2.1 noted academia
rarely has.  It is also how successful shared standards have been built
before.  The World Wide Web Consortium and the Internet Engineering Task Force
steered competing organizations toward common standards through open,
collaborative work, and the life sciences need a similar "dynamic,
collaborative effort to standardize common scientific processes"
[@freedman2015economics].  An open-source QMS gives the field a framework for
that work, and a way to converge over time on best practices the community as
a whole has reviewed and vetted.

### 4.3 Rationale Is Preserved

Boilerplate SOPs record what must be done, but rarely record why.  The
reasoning behind a control, such as the regulation it answers, the
alternatives that were rejected, or the problem it was written to fix, usually
lives only in the memory of the people who wrote it.  In academia, where staff
turnover is high (Section 2.4), those people are often gone within a few
years, and the reasoning goes with them.  The control then becomes something
to follow without understanding, or to quietly drop.

A QMS built on git keeps that reasoning.  Every change is recorded with who
made it, when, and why, and the discussion that led to it stays linked to the
change itself.  The same applies to the QMS's own reviews.  Gap analyses, the
findings they raise, and the remediations that close them become part of the
public record rather than a report filed away and forgotten.

This matters for audits as well as for continuity.  Regulators expect changes
to be explained, not just made.  FDA guidance, for example, asks that
revisions to a study protocol be "date-stamped," with "the rationale for each
change" provided [@fda2023rwe].  A QMS that carries its own reasoning can
answer the question that both an auditor and a new staff member will
eventually ask.  Why do we do it this way?

### 4.4 Network Effects

Each site that adopts a common QMS makes it more valuable to every other site.

For sponsors and regulators, a shared framework means evaluating one QMS rather
than many.  Today, a sponsor considering an academic partner, or data generated
in academia, must assess each institution's quality system on its own terms.
If sites share a common, public QMS, the sponsor can review it once and then
focus on how each site has adapted and followed it.  The University of Kentucky
reports that having "a QM framework familiar to the pharmaceutical/device
industry" broadened its industry collaborations [@littrell2020costs].  A QMS
shared across many institutions extends that familiarity, which directly
narrows the translation gap described in Section 2.2.

For multi-site studies, a shared QMS means sites start from the same
procedures.  Irreproducibility fundamentally "stems from undefined variance in
reagents, practices, and assays between laboratories" [@global2013case].
Sites that follow the same documented procedures remove one source of that
variance by default, rather than negotiating common procedures for each new
collaboration.

These benefits compound.  Every site that adopts the QMS adds to the pool of
reviewers, contributors and evidence that it works, and makes the QMS more
attractive to the next site.  With a commercial eQMS, each new customer adds
revenue for the vendor but nothing for other customers.  With an open-source
QMS, every new adopter increases its value to all the others.

### 4.5 A Teaching Artifact

Academic investigators often "lack experience in drug development and
regulatory processes" [@coller2009traversing], and there are few accessible
ways to gain it.  Regulations and standards are written for compliance, not
instruction, and the working QMSs that show how they are applied in practice
are held privately by the companies and institutions that built them.

An open-source QMS is readable by anyone.  A student or new investigator can
see how an abstract requirement becomes a concrete procedure, form and record,
and, through the history described in Section 4.3, why it was written that
way.  Because it can be copied and modified freely, it can also be practiced
on.  A lab can trial a procedure, or a course can build exercises around it,
without any risk to a live quality system.

Academia is, above all, a training environment.  The high staff turnover that
makes quality systems hard to sustain is "inherent to the training environment
of academia" [@littrell2020costs], which also means a steady stream of
students and trainees passes through every lab.  Institutions that conduct
regulated research already value the opportunity "to teach students, staff,
and faculty how to perform regulated research" [@adamo2014options].  An
open-source QMS lets every institution offer that, whether or not it runs
regulated studies, and sends trainees on to their next position already
literate in quality management.

### 4.6 Extensibility Across Domains

Most of a QMS is not specific to any one kind of research.  Document control,
change control, training records, CAPA and internal audit work the same way
whether a lab is running an observational study or developing software.  The
QMS is therefore structured as a domain-agnostic core, with domain-specific
overlays that add the procedures, forms and regulatory mappings a particular
field needs.  A new domain does not need a new QMS, only a new overlay.

The two domains already built, software medical devices and observational
studies (Section 6), are quite different from each other, which suggests the
core generalizes.  Candidate future domains include imaging core facilities,
biobanks, AI/ML model development and wet-lab protocols, each of which faces
reproducibility and quality pressures of its own.

Medical device startups are a particularly natural extension.  Many begin as
academic spinouts, carrying a discovery out of the lab and into the valley of
death described in Section 2.2.  Discoveries made at academic medical centers
are typically handed to industry for development, yet "early stage
(biotechnology) entities often are poorly suited to this task" [@stamler2003].
A device company generally needs a QMS aligned with ISO 13485 to bring a
product to market, and it needs one at the point when it can least afford one.
The existing software medical device QMS (Section 6) already covers much of
this ground, and a device overlay built on the same core would let a spinout
carry its parent lab's quality system with it rather than starting again from
scratch.

## 5. Implementation: QMS as Code

Git is a version-control system widely used in the software industry.  In Stack
Overflow's 2022 developer survey, 97% of professional developers reported using
it [@stackoverflow2022survey].  Git tracks a collection of files, called a
*repository*, and records every change made to them, including what changed,
who changed it, when, and a message explaining why.  Each recorded change is
called a *commit*, and the sequence of commits forms the repository's history.
The history is designed to be tamper-evident, since changing an earlier commit
changes the identity of every commit after it.  A *tag* marks a particular
point in the history, such as an approved release.

Git is usually used through a hosting platform, or *forge*, such as GitHub,
GitLab, Gitea or Forgejo.  A forge hosts many repositories, each of which can
be public or restricted to named people.  Forges add two key features.  A
*pull request* (a *merge request* on GitLab) proposes a change, shows exactly
what would change, and records the review, discussion and approval before the
change is accepted.  An *issue* is a tracked item, such as a problem report or
a task, with its own discussion and history.  Forges can also run automated
checks on every proposed change, known as *continuous integration* (CI).
Researchers already use these tools for code.  This proposal uses them for the
documents and records of a quality system.

### 5.1 Minimal Primitives

The core requirements of a QMS are generic.  ISO 9001 requires controlled
documents to be reviewed and approved, protected from loss of integrity, and
subject to "control of changes (e.g. version control)" [@iso9001].  ISO 13485
adds that documents be approved "prior to issue", that "the current revision
status of and changes to documents are identified", and that the "unintended
use of obsolete documents" be prevented [@iso13485].  For clinical research,
ICH E6(R2) expects essential documents to be stored in a system that provides
"document identification, version history, search, and retrieval", and data
changes to be documented with "no deletion of entered data" [@fda2018e6r2].
Each of these maps onto a feature that every forge already provides.

| QMS requirement                     | Git or forge primitive                 |
|-------------------------------------|----------------------------------------|
| Version history; identify changes   | Commits                                |
| Current approved version            | Head of a protected main branch        |
| Review and approval before issue    | Pull requests with required approval   |
| Identify released versions          | Tags (optional)                        |
| Nonconformities, CAPA, findings     | Issues with labels                     |
| Standardized forms and records      | Issue, pull request and file templates |
| Access control and confidentiality  | Repository permissions (Section 5.2)   |
| Automated conformance checks        | CI (optional)                          |

Table: QMS requirements and the corresponding git or forge primitives to
implement them.

Because nothing reaches the protected main branch without an approved pull
request, its head is, by definition, the current approved version of every
document.  Each document also carries its own effective date, so a revision
can be approved before it takes effect, for example while staff are
retrained.  Earlier versions remain in the history for reference but not at
the point of use, and staff are trained that the main branch is the only
authoritative source.  Any copy printed or downloaded from it is marked as
uncontrolled.

None of these primitives are exotic.  Each is available on every major forge,
which is what makes the vendor neutrality described in Section 5.3 possible.
Not every requirement maps this cleanly, however.  Electronic signatures that
meet 21 CFR Part 11 need additional work (Section 8.1), and some records, such
as training, may belong in institutional systems rather than a repository
(Section 8.3).

### 5.2 Repository Structure

A QMS built on git is not a single repository but several, each with its own
history and access controls.  How documents and records are divided among
them determines what is shared, what is kept private, and who can see what.
The structure below is a default, which domain overlays and individual sites
can adapt.

- **Controlled documents.**  The Quality Manual, SOPs and templates live in
  one repository.  This is the public, shared repository described in
  Section 4.2, and the one other institutions adopt.
- **Studies and projects.**  Each study or project has its own repository for
  its plans, records, deviations and nonconformities.  Access is restricted to
  the people working on it.
- **Personnel records.**  Records that belong to individuals, such as
  training, need even tighter access.  Options include one repository per
  staff member, a single restricted repository, or the institution's existing
  HR or learning-management system (Section 8.3).

Repositories should also be divided by who routinely inspects them, not only
by who may read them.  Some quality records are shown to regulators and
sponsors as a matter of course, while others are kept internal to protect
candor.  For clinical research, ICH E6(R2) states that "to preserve the
independence and value of the audit function, the regulatory authority(ies)
should not routinely request the audit reports" [@fda2018e6r2].  The line is
not the same everywhere, however.  For medical devices, FDA's Quality
Management System Regulation, effective since February 2026, "gives the FDA
the authority to inspect management review, quality audits, and supplier audit
reports" [@fda2026qmsrfaq].  Keeping these records in separate repositories
lets each domain draw the line where its own regulations require.

### 5.3 Deliberate Vendor Neutrality

The idea of running a QMS on a forge is not new.  GitLab publishes guidance on
"Meeting ISO 13485:2016 Requirements with GitLab", mapping features such as
merge request approvals, protected branches and issue templates onto a medical
device QMS [@gitlab13485].  It is careful to add, however, that GitLab "isn't a
compliance tool and makes no guarantees about compliance" [@gitlab13485].  The
platform is supplied, but the procedures that make it a quality system are left
to each organization.  That is the gap this project fills.

The QMS deliberately uses only features common to all of the major forges,
namely GitHub, GitLab, Gitea and Forgejo.  Every primitive in Table 1 meets
that test, and no feature unique to one platform is required.  Gitea, Forgejo
and the community edition of GitLab are open source and can be self-hosted,
so an institution whose data policies require it can keep its quality records
on its own servers.

Neutrality also protects the records themselves.  Documents and their full
history live in git, and every copy of a repository is a complete one, so
moving to another forge means copying the repository.  Issues and pull request
discussions are stored by the forge rather than in git, but the major forges
can import them from one another.  A commercial eQMS, by contrast, keeps
records in a proprietary database, and leaving the vendor can mean negotiating
an export of the very history an auditor may ask to see.

### 5.4 Cost

Because the QMS needs only features common to every forge (Section 5.3), an
institution can choose the hosting arrangement that suits its budget.

- **Self-hosted.**  Gitea and Forgejo are free, open-source forges that
  provide every primitive in Table 1, including protected branches and
  required approvals [@giteabranches; @forgejobranches].  The cost is a
  modest server and the staff time to administer it.
- **Hosted.**  On hosted forges, the features that turn a forge into a QMS
  are in paid tiers.  On GitHub, protected branches on private repositories
  and required reviewers need the Team plan, listed at $4 per user per month
  [@githubpricing; @githubbranches].  On GitLab, approvals on the free tier
  are "optional and don't prevent merging without approval", and required
  approvals need Premium, at $29 per user per month [@gitlabapprovals;
  @gitlabpricing].  For a team of 20, that is roughly $1,000 or $7,000 a year
  respectively, compared with the tens of thousands of dollars a year typical
  of a commercial eQMS (Section 2.4).
- **Academic programs.**  Both vendors offer free plans to academics, with
  conditions.  GitHub offers free GitHub Team to "verified academic faculty …
  for teaching or academic research" [@githubdiscounts; @githubeducation].
  GitLab for Education offers free licenses to accredited, not-for-profit
  institutions whose "primary purpose" is teaching, for "non-commercial
  academic research", but not for "IT operations or campus administration" or
  "commercial research or revenue generation" [@gitlabeducation].  An
  institution-wide QMS, or a study sponsored by industry, falls outside
  GitLab's terms and is not clearly covered by GitHub's, so these offers suit
  pilots and grant-funded research better than an institution's production QMS.

The larger saving is not in license fees.  As Section 4.1 argued, the real
cost of a QMS lies in writing and maintaining its content, and an open-source
QMS shares that cost across every institution that adopts it.  Removing both
the license fee and the work of building a QMS from scratch addresses the two
main barriers to adoption in academia.

## 6. Prior Work

Several existing efforts partially address parts of the problem described in
Section 2.

### 6.1 Academic Quality Frameworks

The University of Kentucky's Good Research Practice Resource Center, discussed
in Section 4.1, brings GLP-inspired quality management to academic research
through consultation and training [@littrell2020costs].  The closest effort in
mission is the EQIPD Quality System, developed by a consortium funded by the
European Union's Innovative Medicines Initiative.  It defines research quality
as "the extent to which research data are fit for their intended use", sets
out 18 core requirements, and is "free for anyone to use"
[@bespalov2021eqipd].  EQIPD deliberately "does not prescribe any
pre-determined solutions", offering examples through an online toolbox, and it
is designed for non-regulated preclinical research [@bespalov2021eqipd].  It
says what a research quality system must achieve, but leaves each unit to
build its own, and it offers no route to regulatory-grade evidence.  The QMS
proposed here could serve as one implementation of EQIPD's requirements, with
a path to regulated use where it is needed.

### 6.2 Git-Based Quality Systems

The closest efforts in form come from medical device software.

OpenRegulatory publishes markdown templates on GitHub for ISO 13485, IEC
62304, ISO 14971 and IEC 62366, aimed at device companies
[@openregulatorytemplates].  They are licensed CC BY-NC-SA 4.0, however,
which prohibits commercial use and so excludes the spinouts described in
Section 4.6.

The Royal College of Paediatrics and Child Health (RCPCH) runs the ISO 13485
QMS for its Digital Growth Charts on GitHub.  Changes are proposed by pull
request and need "at least one approving review" before merging to a protected
branch, and records such as CAPAs, audits and management reviews are kept as
issues created from templates [@rcpchqms].  It is strong evidence that a
git-native QMS works in a regulated setting, but it serves a single product,
although RCPCH intends to extract "generalisable patterns" into "a shared
template" [@rcpchqms].

The most complete effort we have found is DearAuditor's Open eQMS, released in
2026, "a GitHub-native electronic Quality Management System baseline" for
medical device and regulated software teams [@dearauditorqms].  It covers ISO
9001, ISO 13485 and related standards, with an optional overlay for 21 CFR Part
11, and uses GitHub issues, pull requests, workflows and releases as the
quality system of record.  It also includes a signing ceremony intended for
Part 11 contexts, run by a service outside GitHub that combines a GitHub login
with a PIN [@dearauditorpart11], although the project states that a Part 11
mapping is "not asserted by the baseline" [@dearauditorqms].  Its SOPs are
licensed CC BY-SA 4.0, which permits commercial use but requires derivatives to
adopt the same license.  It is built specifically on GitHub, however, and aimed
at companies rather than academic research.

On the research side, Chen et al. describe a wet lab that runs its experiments
through GitHub issues and version control [@chen2025github], showing that
researchers will adopt these tools.  Their focus is reproducibility within the
lab, not quality management or regulation.

| Effort                                    | Open           | Git-native | SOPs      | Academic | Regulatory |
|-------------------------|------------|------------|----------|----------|------------|
| Kentucky GRP Center [@littrell2020costs]  | No             | No         | Partial   | Yes      | Yes        |
| EQIPD [@bespalov2021eqipd]                | Yes            | No         | Partial   | Yes      | No         |
| OpenRegulatory [@openregulatorytemplates] | Non-commercial | Partial    | Yes       | No       | Yes        |
| RCPCH [@rcpchqms]                         | Public         | Yes        | 1 product | No       | Yes        |
| DearAuditor [@dearauditorqms]             | Share-alike    | Yes        | Yes       | No       | Yes        |
| Chen et al. [@chen2025github]             | Yes            | Yes        | No        | Yes      | No         |
| This proposal                             | Yes (CC0)      | Yes        | Yes       | Yes      | Yes        |

Table: Existing efforts compared with this proposal.

This proposal differs from DearAuditor in four ways: its focus on academic
research, including observational studies; its deliberate neutrality across
forges (Section 5.3); its CC0 license; and a design for electronic signatures
that keeps them in git (Section 8.1).

### 6.3 Our Work

This proposal builds on work already done.  At CorticoMetrics, the author (PW)
built the company's QMS on GitLab, and it supported the FDA 510(k) clearance of
the THINQ software in 2020 [@fdak192051].  The boilerplate SOPs on which that
QMS was built, since published as `qm-sops` [@qmssops], became the starting
point for `obs-qms` [@obsqms], a QMS for academic institutions conducting
observational studies whose data are intended for regulatory submissions.  It
comprises a Quality Manual and 16 SOPs, released under CC0, and maps to ISO
9001, ICH E6(R2), E8(R1), E9(R1) and Q9(R1), GAMP 5 and 21 CFR Parts 11 and 54.
`obs-qms` is a template rather than an operating QMS.  An institution adopts it
by copying the repository, running the workflow described in Section 5 on its
own copy, and editing the SOPs to fit its own structure as it goes.

## 7. Scope of Compliance Claims

No quality system makes an institution compliant by itself.  Compliance
depends on how a system is implemented, followed and audited at each site, so
the claims made for this QMS are deliberately limited to what its design can
support.  They fall into three tiers.

| Tier | Target                                         | What is needed                     |
|------|------------------------------------------------|------------------------------------|
| 1    | Reproducibility, provenance and change control | Git and forge primitives alone     |
| 2    | Domain-specific quality processes              | Primitives plus SOPs and templates |
| 3    | Electronic signatures under 21 CFR Part 11     | Additional work (Section 8.1)      |

Table: Tiers of compliance claims.

**Tier 1** is met by the primitives of Section 5.1 alone.  Any research group
that uses git and a forge as described gains a versioned, attributable history
of its procedures and records, and a reviewed record of every change, whether
or not it adopts the rest of the QMS.

**Tier 2** needs the SOPs and templates as well.  The primitives supply the
document and record control that ISO 9001, ISO 13485 and ICH E6 require
(Section 5.1), but each domain also needs its own quality processes, such as
study design review, monitoring and adverse-event handling for observational
studies, or design control and risk management for medical device software.
The SOPs define those processes, including who reviews and approves, which
records are kept, and for how long.  This is the tier `obs-qms` targets for
observational studies (Section 6.3).

**Tier 3** is a work in progress.  21 CFR Part 11 requires each signed
electronic record to show "the printed name of the signer", "the date and time
when the signature was executed" and "the meaning (such as review, approval,
responsibility, or authorship)" of the signature.  Signatures must be "linked
to their respective electronic records" so that they "cannot be excised,
copied, or otherwise transferred", and those not based on biometrics must
"employ at least two distinct identification components such as an
identification code and password" [@cfr11].  Part 11 also requires "validation
of systems" (Section 8.2).  A pull request approval records who approved a
change and when, but does not by itself meet all of these requirements.  Until
the work described in Section 8.1 is done, records that need a Part 11
signature should be signed in a system that provides one.

## 8. Limitations

### 8.1 Electronic Signatures

The largest compliance gap with a QMS running on git and a forge is that a pull
request approval is not an electronic signature under 21 CFR Part 11.  This
section lists what Part 11 requires (Section 8.1.1), shows which of those
requirements git and a forge already meet and where they fall short (Section
8.1.2), and describes qms-signer, an open-source signing service under
development to close the gaps (Section 8.1.3) [@qmssigner].

#### 8.1.1 What Part 11 Requires

21 CFR Part 11 applies to records that another FDA regulation, known as a
*predicate rule*, requires an organization to keep or submit, when those records
are kept or signed electronically.  FDA interprets this scope narrowly:
electronic records that no predicate rule requires are not Part 11 records.  It
recommends that organizations "determine, based on the predicate rules, whether
specific records are part 11 records" and "document such decisions"
[@fda2003part11].

Part 11 has two sets of requirements.  Subpart B covers electronic records:
the controls an organization must apply (Section 11.10), what a signed record
must show (11.50), and how signatures are tied to records (11.70).  Subpart C
covers the electronic signatures themselves (11.100, 11.200 and 11.300).  The
controls in Section 11.10 are for a *closed system*, "an environment in which
system access is controlled by persons who are responsible for the content of
electronic records that are on the system" [@cfr11].  A forge on which the
institution decides who can see and change its repositories is treated here
as a closed system; open systems need further measures (11.30).

The table below lists the requirements.  The "kind of control" column denotes
what kind of control each one needs.  A *technical* control is something the
software must do, such as asking for a password at signing.  A *procedural*
control is something people must do under the institution's written procedures,
such as checking a new signer's identity.  Many requirements need both: the
software provides the means, and a procedure makes sure it is used as intended.
For example, the software can give each person their own account and refuse to
sign with anyone else's login, but only a procedure can stop people sharing
their passwords.

<!-- Column widths come from the dash counts in the line under the header
     (14:66:20). -->

| Provision | Requirement | Kind of control |
| -------------- | ------------------------------------------------------------------ | -------------------- |
| 11.10(a) | Validation of the system, including "the ability to discern invalid or altered records" | Both |
| 11.10(b) | Accurate and complete copies of records, in human-readable and electronic form, for inspection by FDA | Technical |
| 11.10(c) | Protection of records so they can be retrieved throughout the retention period | Both |
| 11.10(d) | Access limited to authorized individuals | Technical |
| 11.10(e) | "Secure, computer-generated, time-stamped audit trails to independently record the date and time" of entries and actions that create, change or delete records, kept as long as the records; changes to records "shall not obscure previously recorded information" | Technical |
| 11.10(f) | Checks, "as appropriate", that steps happen only in the permitted order | Technical |
| 11.10(g) | Checks that only authorized individuals can use the system, sign a record or change it | Technical |
| 11.10(h) | Checks, "as appropriate", of the device that data or instructions come from | Technical |
| 11.10(i) | People who build, run or use the system have the education, training and experience for their tasks | Procedural |
| 11.10(j) | Written policies that hold people accountable for actions taken under their electronic signatures | Procedural |
| 11.10(k)(1) | Control of who receives, can see and uses the documentation for running and maintaining the system | Both |
| 11.10(k)(2) | Revision and change control of that documentation, with "an audit trail that documents time-sequenced development and modification" of it | Both |
| 11.50(a) | Each signed record shows "the printed name of the signer", "the date and time when the signature was executed", and "the meaning (such as review, approval, responsibility, or authorship)" of the signature | Technical |
| 11.50(b) | These three items are controlled like the record itself, and appear in "any human readable form" of it, on screen or on paper | Technical |
| 11.70 | Signatures are linked to their records so that they "cannot be excised, copied, or otherwise transferred to falsify an electronic record by ordinary means" | Technical |
| 11.100(a) | Each electronic signature is "unique to one individual", and never reused by or reassigned to anyone else | Both |
| 11.100(b) | The organization verifies each person's identity before giving them an electronic signature | Procedural |
| 11.100(c) | The organization certifies to FDA, in a letter signed by hand, that its electronic signatures are "intended to be the legally binding equivalent of traditional handwritten signatures" | Procedural |
| 11.200(a)(1) | At least "two distinct identification components such as an identification code and password", all of them at every signing; within "a single, continuous period of controlled system access", signings after the first need at least one, which only the signer can use | Technical |
| 11.200(a)(2) | Signatures are "used only by their genuine owners" | Both |
| 11.200(a)(3) | Use of someone's signature by anyone else "requires collaboration of two or more individuals" | Both |
| 11.300(a) to (c), (e) | Each combination of identification code and password is unique; issued codes and passwords are periodically checked or renewed; lost or compromised tokens and cards are deauthorized and replaced; and those devices are tested when issued and periodically | Both, by the institution's login system |
| 11.300(d) | Safeguards against unauthorized use of passwords and identification codes, and reporting of any attempt "in an immediate and urgent manner" | Technical |

Table: The requirements of 21 CFR Part 11 for a closed system, and the kind of
control each needs.

The controls of 11.300(a) to (c) and (e) belong to the institution's login
system, usually run by an IT department, rather than to git, the forge or any
signing software.  It enforces unique and renewed passwords, and the IT
department's procedures handle lost or compromised credentials.

Not all of these are enforced equally.  In its 2003 guidance, which its 2024
guidance still relies on, FDA says it does "not intend to take enforcement
action to enforce compliance with the validation, audit trail, record retention,
and record copying requirements of part 11": validation (11.10(a)), audit trails
(11.10(e) and (k)(2)), record retention (11.10(c)) and record copying
(11.10(b)).  The predicate rules still apply [@fda2003part11].  FDA continues to
enforce the rest, including the "requirements related to electronic signatures",
and gives Sections 11.50, 11.70, 11.100, 11.200 and 11.300 as examples.  Its
2024 guidance on clinical investigations adds that, even where no predicate rule
requires such documentation, "it is nonetheless important to have audit trails
or other physical, logical, or procedural security measures in place"
[@fda2024part11qa].

#### 8.1.2 What Git and a Forge Provide

Consider Alice approving a pull request that revises an SOP.  She is logged in
to the forge, perhaps through the institution's single sign-on.  She reads the
change, clicks Approve, and the forge records a *review* in its database: her
account, the state "Approved", the commit she approved, and the time.  Branch
protection then allows the change to be merged into the main branch.

This already meets a good part of 21 CFR Part 11.  As long as accounts are not
shared, each approval belongs to one person (11.100(a)), and repository
permissions limit who can see and change the records (11.10(d)).  Git records
every change to every document, with the old and new text, who made it and the
reason given, and earlier versions stay in the history (11.10(e)), though the
dates git records can be set to anything (gap 2 below).  Every clone is a
complete copy of the records and their history (11.10(b), (c)).  Branch
protection enforces a review before merging (11.10(f)), and the forge can be set
to discard approvals when new commits are pushed and to merge only branches that
are up to date with the main branch, so that what is merged is what was
approved.  System documentation kept in a repository is under the same revision
control (11.10(k)).  The institution's login system manages passwords and second
factors (11.300(a) to (c), (e)).

However five gaps remain.

1. **No authentication at the moment of signing** (11.200(a)(1)).  A forge
   session lasts days or weeks, so an approval is one click in a session that
   may have started long before.  Part 11 requires every signature component at
   each signing, except that later signings within one continuous session need
   only one, which only the signer can use.  GitHub, Gitea and Forgejo have no
   setting that asks for the password again before an approval.  GitLab's paid
   tiers do: "Require user re-authentication (password or SAML) to approve",
   which, its documentation says, "enables an electronic signature for
   approvals, such as the one defined by Code of Federal Regulations (CFR) Part
   11" [@gitlabapprovalsettings].  The other four gaps remain even then.
2. **The approval is not part of the record** (11.70).  The approval, and the
   time it was given, are a row in the forge's database.  The forge takes the
   time from its own clock, so the user cannot set it, but an administrator
   can change the row without trace, nobody outside the forge can check it,
   and it may be lost when the institution moves to another forge.  Git's own
   dates are no substitute: they come from the clock of the computer that made
   each commit, and can be set to anything.
3. **The record does not show what Part 11 requires** (11.50).  The forge
   records a username, and the display name is profile text the user can
   change, not a controlled printed name.  "Approved" is the only meaning, so
   authorship, review and QA approval cannot be told apart.  And none of it
   appears on the document: a reader who opens or prints the SOP sees no
   approvals at all.
4. **Limited checks of signing authority** (11.10(g)).  The forge can limit
   whose approvals count, and a CODEOWNERS file can require a review from
   particular people or teams before a change to particular files is merged,
   so that, for example, a change to the Quality Manual needs the approval of
   someone in the QA team [@giteabranches].  But an approval does not say in
   which role it was given, so the forge cannot check rules about roles.  It
   refuses an approval from the person who opened the pull request, but not
   from the document's author if someone else opened it.  Such rules can only
   be checked by hand, for example by QA before approving.
5. **One person can misuse another's approval, unnoticed** (11.200(a)(3),
   11.300(d)).  A forge administrator can act as any user: some forges have an
   impersonation feature, and on a self-hosted forge an administrator can
   reset a user's password or edit the database directly.  No second person is
   needed.  And because the forge has no notion of a signing attempt, nothing
   reports a failed or suspicious one to QA.

#### 8.1.3 How qms-signer Closes the Gaps

qms-signer is an open-source service that runs alongside an unchanged Forgejo
instance [@qmssigner].  Review and discussion stay in the pull request.
qms-signer adds a signing step at the end, using the institution's own login
system to confirm who is signing and an independent timestamping authority to
confirm when.

Signing works as follows, for Carol, the QA Representative, signing a revised
SOP:

1. Carol follows the Sign link that qms-signer has posted on the pull request.
   qms-signer's page shows exactly what she will sign, document by document,
   and the rows of each Approvals table that she may sign.
2. She ticks her row.  qms-signer shows the meaning of what she is about to
   sign and sends her to the institution's login page, which asks for her
   password and second factor even though she is already logged in.
   qms-signer checks that the login is new, that it was made for this
   signing, and that the person who logged in is Carol.
3. qms-signer writes a signature record: the document and its exact content,
   Carol's legal name, her role and its meaning, and the time.  It signs the
   record with its own cryptographic key and stores it in the repository as a
   git *tag*, a named object that here points at the exact content of the
   document.  A timestamping authority adds a signed statement of the time.
4. When every row of every document in the pull request is signed, qms-signer
   writes each signer's name, meaning and time into the document's Approvals
   table.  Branch protection allows the merge only then.
5. Every 15 minutes, qms-signer checks that every document on the main branch
   carries complete, valid signatures, and alerts QA if one does not.

Each gap of Section 8.1.2 is closed as follows.

1. **Authentication at the moment of signing.**  Every signing requires a new
   login with every component, so it meets the stricter of Part 11's two
   rules, and with it the other (11.200(a)(1)).  The login system's signed
   reply, which names the signing it was made for, is kept as evidence.  One
   login can cover several rows ticked at once; the signing policy can limit
   this to one row per login.
2. **The signature is part of the record.**  The tag names the document's
   content by its hash and carries qms-signer's signature, so changing the
   content, or moving the signature to other content, makes the check fail
   (11.70).  Because the tag is in the repository, it travels with every
   clone and survives a move to another forge, and anyone can check it with
   qms-signer's verifier, `qms-verify`, or by hand with standard tools,
   without qms-signer or the forge.  The time of each signature comes from an
   RFC 3161 timestamping authority, an independent service that signs a
   statement that given data existed at a given time.  This goes further than
   Part 11 requires: it shows that not even whoever runs qms-signer could
   have backdated a signature.  Each document is signed separately, against
   its own Approvals table.
3. **The record shows the name, the date and time, and the meaning.**  A
   *signer registry*, a file in the repository that changes only through a
   signed change, maps each person's forge account and institution login to
   their legal name and their roles (11.50(a)(1)).  The meanings come from the
   roles in the document's Approvals table, such as Author, Approver and QA
   Representative, and are part of the signed record (11.50(a)(3)).  The date
   and time in the table are the timestamping authority's (11.50(a)(2)).  The
   filled Approvals table puts all three items in the document itself, so they
   appear wherever it is read, in the forge or on paper (11.50(b)), and
   qms-signer checks that the table matches the signatures.
4. **Checks of signing authority.**  The registry grants each person roles for
   particular kinds of document, such as Approver for SOPs, from and until
   given dates.  A *signing policy*, also in the repository, says which roles
   each kind of document needs and which roles one person may not hold on the
   same document, such as author and QA approver (11.10(g)).  qms-signer
   checks these rules before each signing, and the verifier checks them again
   afterwards.  Changes to the registry and the policy are themselves signed
   by the QA Representative, starting from versions approved on paper when the
   system is set up.
5. **Misuse needs two people, and is reported.**  To sign as Carol, someone
   needs Carol's institution login, not only her forge account.  When the
   forge, the signing service and its key, and the login system each have
   their own administrator, no one of them can sign as someone else alone
   (11.200(a)(3)).  This includes whoever runs the signing service: the login
   system's signed reply is kept in the repository, and it counts only if it
   verifies with a key that a separate program, run by the forge's
   administrator, fetched from the login system and recorded.  Five failed
   logins within 15 minutes lock signing and
   alert QA and IT security, a login by anyone other than the signer is
   reported at once, and each signer is emailed a receipt for every signature
   made in their name (11.300(d)).  An audit log records every login, signing
   and alert.  Each entry includes a fingerprint of the one before, and the
   latest fingerprint is regularly stored in a signed, timestamped tag in the
   repository, so that changing or removing an entry is detectable, even by
   whoever runs the server (11.10(e)).

The table below summarizes the five gaps.

<!-- Column widths come from the dash counts in the line under the header
     (20:14:28:38). -->

| Gap | Part 11 | Git and a forge alone | With qms-signer |
| -------------------- | -------------- | ---------------------------- | -------------------------------------- |
| 1. Authentication at signing | 11.200(a)(1) | One click in a long-lived session (except GitLab's paid tiers) | A new login with every component at each signing |
| 2. Signature linked to record | 11.70 | A row in the forge's database | A signed tag on each document's exact content, with a trusted timestamp, kept in git and checkable by anyone |
| 3. What the record shows | 11.50 | A username and a single meaning, on the pull request page only | Legal name from a controlled registry, the role's meaning and the time, written into the document |
| 4. Signing authority | 11.10(g) | Who may approve which files; no check of roles | Roles by kind of document, with dates and separation of duties, checked at and after signing |
| 5. Misuse and its reporting | 11.200(a)(3), 11.300(d) | An administrator can act as any user; nothing is reported | Needs the person's institution login; lockout, alerts and receipts; a tamper-evident audit log |

Table: Part 11 gaps left by git and a forge, and how qms-signer closes them.

A bot that copies each approval from the forge into the document, with the
approver's name, role and time, might seem to close gaps 2 and 3.  For its
records to be trustworthy, though, it has to do three things.  It has to sign
what it writes, because an unsigned line in a document can be copied into
another document by an ordinary edit (11.70).  It has to take each signer's
name from a source the signer cannot edit, which, as gap 3 notes, a forge's
display name is not.  And it has to confirm each signer through a login that
the forge's administrators do not control, because a forge administrator can
act as any user (gap 5).  A bot that does the third is no longer copying
approvals: the signing happens at its login, not at the forge's Approve button.
That is how qms-signer works.  It takes names from the signer registry, asks
for the institution's login at every signing, which also closes gap 1, signs
each document with a timestamped tag, and then fills in the Approvals table
from those signatures.  DearAuditor takes a similar approach on GitHub: it
takes names from a registry in the repository and asks for a PIN of its own,
but when we reviewed it in October 2026 its signature records were not signed
with any key [@dearauditorqms].

The procedural requirements in the first table remain the institution's to
meet: verifying each signer's identity before enrolling them, the letter to
FDA, training, and the policy that holds signers accountable.  So do the
procedural halves of the requirements marked "Both", such as forbidding shared
accounts and giving the forge, the signing service and the login system
different administrators.  So does setting up the forge as qms-signer needs,
for example merging only branches that are up to date with the main branch, and
keeping it that way; qms-signer checks most of these settings on a schedule and
emails the results to QA.  The controls of 11.300(a) to (c) and (e) come from
the institution's login system, under an agreement with IT.  The `obs-qms` SOPs
already require these, and qms-signer comes with work instruction templates and
a validation package for an institution to adopt.  Device checks (11.10(h))
apply "as appropriate"; whether they apply to a web application is for the
institution's risk assessment to decide.

Some limitations remain:

- qms-signer works only with Forgejo.  The signatures themselves do not
  depend on the forge, but the service uses Forgejo's interfaces, so
  supporting other forges is future work.
- Content that reaches the main branch without valid signatures, for example
  through a merge forced by a forge administrator, is detected rather than
  prevented: QA is alerted within 15 minutes.
- Two-person control depends on different people administering the forge,
  the signing service and the login system, which a small institute may not
  have.
- Where no suitable institution login is available, qms-signer can use the
  forge's own password and authenticator code instead.  A forge administrator
  could then sign as someone else alone, so the signing policy can forbid this
  method.
- Only documents kept as files are signed.  Records kept as forge issues,
  such as nonconformance reports, are not yet covered.
- qms-signer has been tested in a demonstration environment but not yet used
  by an institution.

### 8.2 Platform Validation

Part 11 requires that a system holding electronic records be validated
(11.10(a)), and the predicate rules expect the same even where FDA does not
enforce that clause (Section 8.1.1).  Being open source does not remove this
requirement.  A system is validated as installed, for its intended use, so the
project cannot validate the platform once on behalf of every institution.  What
it can share is the validation package, in the same way it shares the SOPs
(Section 4.1).

For qms-signer, that package exists [@qmssigner].  It contains a validation
plan, user requirements traced to Part 11, functional and design
specifications, installation, operational and performance qualification
protocols, a traceability matrix and a report template.  The project fills in
what is the same everywhere, and the institution adds its own results and
approvals.  The operational qualification is qms-signer's automated test
suite, run against the installed version.  The performance qualification is a
dry run with the real signers and the real login system, followed by
deliberate attempts to defeat the controls, such as forcing unsigned content
onto the main branch.

The forge is treated differently.  It is configurable off-the-shelf software,
and the QMS relies on a small part of it: protected branches, required
approvals and repository permissions.  We propose that an institution validate
that configuration rather than the forge as a whole.  The qms-signer package
already checks these settings at installation and on a schedule afterwards.  A
hosted forge cannot be qualified at installation, and its vendor can change it
without notice, so it is assessed as an outsourced service and its
configuration is tested on acceptance and at periodic review.

Three limitations remain.  No institution has yet executed the package, so its
cost in staff time is unknown.  An institution that runs the QMS without
qms-signer, at Tier 1 or Tier 2 (Section 7), has no equivalent package for the
forge alone.  And validation is not done once: the tests are repeated after
each upgrade of qms-signer, the forge or the login system.

### 8.3 Training Records and Non-Document Controls

Git and a forge suit documents that are written as text, changed
occasionally and reviewed line by line.  Not every record a QMS requires is
like that, and the approach in Section 5 fits some of them poorly.

Training records are the clearest case.  In `obs-qms`, each person signs an
attestation for each controlled document assigned to them, their supervisor
countersigns it, and both do so again after every substantive revision
[@obsqms].  The result is a large number of small records about individuals.
They can be kept in a restricted repository (Section 5.2), but three problems
follow.  A forge has no notion of who has been assigned a document or who is
due to retrain, so that tracking is done by hand.  The records are personal,
and git's history is designed not to be rewritten, which sits poorly with
records an institution may later have to correct or delete.  And qms-signer
signs controlled documents, not attestations (Section 8.1.3).  Many
institutions already run an HR or learning-management system that handles
assignment, reminders and access.  The QMS therefore specifies what a training
record must contain and leaves where it is kept to the institution.

Records kept as forge issues, such as nonconformities and CAPAs, have a
related weakness.  Issues are stored in the forge's database rather than in
git (Section 5.3).  They can be edited after the fact, they do not carry the
tamper-evident history that documents do, and they are not yet signed.  Where
a predicate rule requires such a record to be signed, it is, for now, written
as a file and approved like a document.

Finally, some controls are not documents at all.  Study data are often too
large or too sensitive for a repository and belong in a validated data system.
Scanned forms, images and instrument output are binary files that git can
store but cannot usefully compare.  Equipment calibration, sample storage and
access to facilities are physical controls.  In each case the repository holds
the procedure and a text record that identifies the item and where it is kept,
while the item itself stays in the system suited to it.  An auditor therefore
has to look in more than one place, and the QMS must say which system is
authoritative for each kind of record.

### 8.4 Cultural Adoption

The hardest limitation is not technical.  A QMS works only if people follow it,
and academic incentives do not reward that.  Careers are built on publications
and grants, not on documented process, and investigators are used to running
their laboratories as they see fit.  Quality procedures are easily seen as
bureaucracy imposed from outside.  Removing the cost of the software and the
SOPs (Section 5.4) does not remove the effort of working to them, and with the
staff turnover described in Section 2.4, that effort has to be renewed with
each new cohort.

The tools add a barrier of their own.  Git is routine for researchers who
write software, but not for bench scientists, study coordinators or
administrators, and branches and pull requests are unfamiliar ideas.  The
barrier is lower than it first appears.  Every major forge lets a user edit a
document, propose the change and review someone else's in a web browser, so
most staff never need to install git or use a command line.  Chen et al.
report a wet lab that runs its experiments this way [@chen2025github].  Still,
each institution needs at least one person who understands the platform well
enough to maintain it and to help the others.

The approach also requires controlled documents to be written as plain text,
such as markdown, rather than in Word or Excel.  Review and approval depend on
seeing exactly which lines changed (Section 5.1), and a changed Word file
appears only as a file that is different, so a reviewer cannot see what they
are approving.  Most staff are used to Word, tracked changes and review by
email, and giving these up is a real cost.  Templates reduce it, and documents
can be rendered to PDF or Word for reading and distribution, as `obs-qms`
already does [@obsqms], while the text remains the controlled version.

Adoption does not have to happen all at once.  The tiers of Section 7 are also
a path.  A single laboratory can start at Tier 1 by putting its protocols
under version control and review, with no SOPs and no commitment to a
regulation.  An institute can then adopt the SOPs for one study, and add
electronic signatures only when a sponsor or regulator requires them.  Each
step is useful by itself, which matters in a setting where the full system
cannot be mandated.  Whether researchers take these steps in practice is what
the pilot described in Section 9 is meant to find out.

