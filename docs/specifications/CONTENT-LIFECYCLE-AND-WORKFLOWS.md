# PUBLORE Content Lifecycle and Workflow Model

- **Status:** Proposed functional architecture
- **Version:** 0.1
- **Last updated:** 2026-12-17
- **Purpose:** Define lifecycle states and workflow behaviours across publishing and enterprise domains.
- **Implementation status:** Not authorised

## 1. Separate content, workflow and publication

PUBLORE must keep three concepts separate:

- **Content revision:** what the document contains at a specific immutable revision.
- **Workflow instance:** what tasks, reviews, decisions and approvals are currently required.
- **Publication release:** what approved revision was released to a specific channel at a specific time.

A workflow state change does not rewrite the content. A new content revision does not silently replace an existing publication release. A publication release references an immutable content revision and its approved output artefacts.

## 2. Generic lifecycle

    CREATED
      -> DRAFT
      -> READY_FOR_SUBMISSION
      -> SUBMITTED
      -> SCREENING
        -> RETURNED_FOR_REVISION -> DRAFT
        -> REJECTED
        -> ACCEPTED_FOR_REVIEW
             -> REVIEW_IN_PROGRESS
             -> REVISION_REQUIRED -> DRAFT / RESUBMITTED
             -> EDITORIAL_DECISION
                  -> APPROVED_FOR_RELEASE
                  -> REJECTED
      -> RELEASE_PREPARATION
      -> SCHEDULED or APPROVED_FOR_PUBLICATION
      -> PUBLISHED
      -> CORRECTED / SUPERSEDED / WITHDRAWN / RETRACTED / ARCHIVED

This is a configurable lifecycle pattern. Not every document type uses every state.

## 3. State definitions

| State | Meaning | Public visibility |
|---|---|---|
| Created | Empty or initial content object exists | Never public by default |
| Draft | Editable working revision | Authorised collaborators only |
| Ready for submission | Author declares submission package ready | Restricted |
| Submitted | Immutable submission snapshot created | Restricted |
| Screening | Initial editorial or policy checks | Restricted |
| Review in progress | One or more review tasks active | Restricted |
| Revision required | Changes requested with reason and scope | Restricted |
| Approved for release | Required decision(s) satisfied | Restricted until release |
| Release preparation | Outputs and metadata being prepared | Restricted |
| Scheduled | Approved release scheduled under policy | Public at release time |
| Published | Immutable release is available to its audience | According to channel |
| Corrected | New release supersedes or annotates a prior release | Public notice where appropriate |
| Withdrawn | Release no longer distributed under policy | Tombstone/status record retained as policy requires |
| Retracted | Formal retraction record linked to affected release | Public record where appropriate |
| Archived | Lifecycle closed and preserved under retention rules | Access policy dependent |

## 4. Workflow definition model

A workflow definition must specify:

- Workflow ID and version.
- Applicable content types and domain profiles.
- States and permitted transitions.
- Entry and exit conditions.
- Actor roles and eligibility.
- Assignment rules.
- Separation-of-duty constraints.
- Required evidence and declarations.
- Parallel task or quorum rules.
- Deadlines and escalation.
- Return/rework paths.
- Exception and appeal paths.
- Notifications and event outputs.
- Audit requirements.
- Version migration policy.

## 5. Workflow instance model

Each instance must record:

- Stable instance ID.
- Workflow definition/version.
- Content ID and revision at entry.
- Tenant/organisation scope.
- Current state.
- Task and assignment records.
- Decisions and reasons.
- Evidence and attachments.
- Actor and timestamp.
- Policy evaluation reference.
- Correlation ID.
- Deadline and escalation history.
- Completion or termination reason.

## 6. Parallel review and quorum

Workflows may require multiple independent reviewers, technical approvers or policy owners. Rules must explicitly define whether all, any, a quorum or a designated role is required.

A task completed by one reviewer must not silently satisfy another reviewer role. A reviewer must not be assigned where an applicable conflict or separation-of-duty policy prohibits it.

## 7. Version pinning

- An in-flight workflow remains pinned to the workflow version with which it started.
- A content revision submitted for review is immutable.
- New edits create a new revision and may require a new review round.
- Changing a workflow definition affects new instances by default.
- Migration of active instances requires a documented, auditable migration plan.

## 8. Publication release integrity

A release record binds:

- Content document and immutable revision.
- Publication or channel.
- Metadata snapshot.
- Rights and licence state.
- Access policy and embargo.
- Approval decision references.
- Renderer and output profile versions.
- Output file checksums.
- Fidelity and accessibility reports.
- Release timestamp and responsible actor.
- Persistent public URL or internal reference.

A release must not be silently replaced. Corrections and new editions create explicit release relationships.

## 9. Domain workflow examples

| Domain | Example flow | Additional control |
|---|---|---|
| Open article | Draft -> author check -> moderation -> publish | Abuse and copyright review |
| Academic article | Submission -> screening -> peer review -> decision -> release | Reviewer conflict, anonymity, ethics |
| Technical procedure | Draft -> technical review -> safety/quality approval -> controlled release | Version applicability and controlled copies |
| Corporate policy | Draft -> legal/HR/security review -> executive approval -> effective date | Separation of duties and effective dates |
| Public-sector notice | Draft -> policy owner review -> accessibility/legal checks -> authorised publication | Records and public accountability |
| Learning resource | Draft -> educator review -> accessibility review -> course release | Learner access and version compatibility |

## 10. Comments, annotations and review confidentiality

Review comments should anchor to stable node identifiers or robust text selectors. If content changes, the system must show whether an annotation still resolves accurately.

Peer-review confidentiality and reviewer identity must be governed separately from public author attribution. Public release must not leak hidden reviewer identities or confidential reports unless the selected review model explicitly permits disclosure.

## 11. Exception handling

Every exception must include:

- Reason.
- Requesting actor.
- Authorising actor.
- Scope and duration.
- Compensating control.
- Audit record.
- Review/expiry date.

No exception may disable non-overridable platform security constraints.

## 12. Acceptance scenarios

- A rejected transformation cannot advance to release.
- A draft cannot become public through a UI-only state change.
- A published release remains reproducible from its revision and renderer profile.
- A new revision does not mutate a prior release.
- A reviewer cannot view content outside their assigned scope.
- A workflow update does not silently alter an active instance.
- An expired embargo follows explicit policy.
- A correction or retraction remains linked to affected releases.
- A deleted or inaccessible asset does not silently disappear from the release record.
- Public search cannot expose restricted workflow metadata.

## Related documents

- [Master Architecture](../architecture/MASTER-ARCHITECTURE.md)
- [Master Requirements Catalogue](MASTER-REQUIREMENTS-CATALOGUE.md)
- [Traceability Matrix](TRACEABILITY-MATRIX.md)
