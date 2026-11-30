Read the plan document at <path/to/plan.md>. It has been
reviewed and approved. Your job is to break it into
implementation specs. Do NOT write any implementation code.

## Output
- Create one markdown file per spec in /specs, named
  SPEC-XX-short-name.md (e.g. SPEC-01-network-baseline.md)
- Create /specs/README.md with an index table: ID, title,
  type (infra/app), depends on, and a suggested build order
  grouped into phases

## Ordering rules
1. Phase 0 is foundational IaC: networking, data stores,
   IAM/secrets, CI/CD, environments. Anything multiple
   features depend on goes here.
2. The last Phase 0 spec is a walking skeleton: a minimal
   v2 endpoint deployed end to end through the real infra
   and pipeline.
3. Infra needed by only one feature gets its own spec placed
   immediately before that feature's spec, not in Phase 0.
4. Never let a spec depend on one numbered after it.

## Each spec must use this structure
# SPEC-XX: Title
## Context  (1-2 sentences + link to the plan section)
## Scope  (In / Out, explicitly)
## Dependencies  (Blocked by / Blocks, by spec ID)
## Interface / Contract
   App specs: request/response shapes, status codes, errors.
   IaC specs: resources created, outputs exposed (names,
   ARNs, connection strings) that later specs consume.
## Implementation Notes  (decisions already made in the plan)
## Acceptance Criteria  (checkboxes, each one testable;
   use Given/When/Then where it fits. For IaC include things
   like "plan shows no drift after apply", "resource is
   reachable from X but not Y", "destroy and re-apply works")
## Testing
## Definition of Done

## Constraints
- Each spec should be completable in roughly 1-3 days.
  Split anything larger.
- Only use information in the plan. If something is
  ambiguous or missing, do not invent it. Add it to an
  "Open Questions" section in that spec and list all open
  questions in the README too.
- Keep the plan as the source of truth: link to it rather
  than copying its reasoning.
