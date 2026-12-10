# Decision records

Each file here is an architecture decision record (ADR). How records are written, changed and superseded is defined in [protocol rule 1](../SESSION-PROTOCOL.md#1-decided-means-in-the-repo).

| Number | Title | Status |
| --- | --- | --- |
| 0001 | [Rebase-only merges](0001-rebase-only-merges.md) | Accepted |
| 0002 | [Restart Lanternbook from a Lamplighter template](0002-restart-lanternbook-from-template.md) | Accepted |
| 0003 | [Credentials and identities](0003-credentials-and-identities.md) | Partly superseded by 0010 |
| 0004 | [Developer experience over security when they conflict](0004-developer-experience-over-security.md) | Accepted |
| 0005 | [Network inspection](0005-network-inspection.md) | Accepted |
| 0006 | [One commit format in every repo I work in](0006-one-commit-format.md) | Accepted |
| 0007 | [One documentation standard in every repo I work in](0007-one-documentation-standard.md) | Accepted |
| 0008 | [GitHub Issues for personal projects](0008-github-issues-for-personal-projects.md) | Accepted |
| 0009 | [The reviewer is advisory](0009-reviewer-is-advisory.md) | Accepted |
| 0010 | [Agents push branches and open pull requests in personal repos](0010-agents-open-pull-requests.md) | Accepted; push credential changed by 0011, merge rule by 0013 |
| 0011 | [The agent's token may push where a repo has no deploy key](0011-agent-token-may-push.md) | Accepted; merge rule changed by 0013 |
| 0012 | [Agents may change CI when asked, add no dependency unasked, and test behavior changes](0012-agent-rules-ci-dependencies-tests.md) | Accepted |
| 0013 | [A repo may allow its agent to merge](0013-repo-may-allow-agent-merging.md) | Accepted |
