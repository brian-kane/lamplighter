# 0013: A repo may allow its agent to merge

Status: Accepted

Date: 2026-12-09

## Decision

- An agent never merges, except as the repo's CLAUDE.md explicitly allows. Silence there allows nothing.
- The exception covers only what that CLAUDE.md names, such as turning on auto-merge under stated conditions.
- An agent never pushes `main`, in any repo.
- This replaces "never merges" in [0010](0010-agents-open-pull-requests.md) and [0011](0011-agent-token-may-push.md). The rule is in [agents/shared-rules.md](../../agents/shared-rules.md) under Boundaries.

## Reason

- seekers-lab lets an agent turn on auto-merge for a reviewed pull request that leaves nothing for the owner, which the shared rule forbade, so the two rules disagreed.
- Which pull requests are safe to merge unread depends on the repo's checks and review, so the repo is the place to allow it.

Gap: nothing in this repository enforces the rule. What stops a disallowed merge is whatever each repo sets up.

## Alternatives rejected

- Keep "never merge" absolute: clean pull requests wait on the owner.
- Allow auto-merge in every repo: repos without the checks and review to justify it would get it too.

## Revisit trigger

- An agent merges something its repo's CLAUDE.md did not allow.
