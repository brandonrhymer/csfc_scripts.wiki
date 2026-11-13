# CSfC administration scripts

Focused tools for routine Windows, RHEL, and Configuration Manager administration. This Wiki is an orientation page; versioned script runbooks remain the source of truth.

## Start with a runbook

- [Operator start guide](https://github.com/brandonrhymer/csfc_scripts/blob/main/docs/operator-start-here.md)
- [Windows tools](https://github.com/brandonrhymer/csfc_scripts/blob/main/windows/README.md)
- [RHEL tools](https://github.com/brandonrhymer/csfc_scripts/blob/main/linux/README.md)
- [MECM toolkit](https://github.com/brandonrhymer/csfc_scripts/blob/main/mecm/README.md)
- [Attended KRBTGT rotation](https://github.com/brandonrhymer/csfc_scripts/blob/main/windows/reset-krbtgt/README.md)
- [Text sanitizer](https://github.com/brandonrhymer/csfc_scripts/blob/main/obfuscation/README.md)
- [Validation coverage and limits](https://github.com/brandonrhymer/csfc_scripts/blob/main/docs/validation.md)

## Delivery and priorities

Follow the [delivery Project](https://github.com/users/brandonrhymer/projects/3), [Issues](https://github.com/brandonrhymer/csfc_scripts/issues), and [Milestones](https://github.com/brandonrhymer/csfc_scripts/milestones).

1. [Stabilization and delivery foundations](https://github.com/brandonrhymer/csfc_scripts/milestone/1): KRBTGT failure triage, ClamAV timeout correction, existing-tool maintenance, and reviewed GitHub workflows.
2. [MECM client remediation batch 1](https://github.com/brandonrhymer/csfc_scripts/milestone/2): eleven prioritized scripts, beginning with selective client-cache cleanup and overdue client-health evaluation. Develop locally, validate against documented criteria and an approved MECM pilot, then obtain publication approval.
3. [Later site maintenance](https://github.com/brandonrhymer/csfc_scripts/milestone/3): distribution-point cleanup and WSUS/SUP gaps after reviewing native capabilities.

## Evidence and contribution

Full runtime and lab validation remain incomplete. Source review, mock tests, and CI results have distinct scopes; none authorizes an operational change. Read the selected package's prerequisites, effects, interruption handling, and escalation instructions.

Use sanitized Issues for bounded work and Discussions for general product questions. Review pull requests before merging. Agent-generated changes receive the same review and validation. GitHub coding-agent availability is separate from repository profile files.

Keep credentials, real hostnames, network addresses, inventories, packages, deployment policy, and runtime reports outside public GitHub content. Report vulnerabilities privately through the repository's Security advisory reporting option.
