# Data safety for clinical users

Last verified: 2026-12-07

This pack may be used by a clinician, but it is not a substitute for organizational policy, data-processing agreements, or legal/compliance review.

- Do not place patient-identifiable information, medical record exports, credentials, or organization-restricted data in this repository.
- Do not assume a consumer AI subscription is approved for protected clinical data.
- For real clinical data, follow the institution's approved systems, contracts, retention rules, and access controls.
- When building clinical software, separate medical-content validation from software correctness. Verify clinical claims against appropriate primary sources/guidelines and software behavior against tests.

## Enterprise Frontier Safeguards (November 23, 2026 beta)

Legacy ZDR, EFS ZDR and HIPAA readiness are separate arrangements. EFS is available to eligible organizations with an approved workspace on the Claude Platform, Claude Platform on AWS, and Anthropic-managed Google Cloud; provider arrangements may differ. Anthropic does not retain prompts/responses covered by EFS, but encrypted safety records are written to customer-owned cloud storage and the organization remains responsible for reviewing flagged cases. Anthropic-managed storage does not qualify as EFS. This is not local-only processing, a general no-storage promise, a BAA or a guarantee of PHI eligibility.

EFS covers Messages API traffic in the configured workspace; feature-specific storage such as Files API, Batch results, code execution containers and Managed Agents sessions falls outside it. The platform's feature eligibility table governs Legacy ZDR, EFS and HIPAA separately. Do not assume the API will reject non-ZDR features. Confirm the actual organization's agreement, workspace and every feature used before sending any sensitive material. No retention changes or clinical data transfers are authorized by this note.

## Enterprise file checks (December 4, 2026 beta)

Inference hooks can screen certain claude.ai uploads before they are stored. Coverage, rollout, failure handling and metadata versus file-content transfer are configurable; not every file or route is covered, and HIPAA-ready Enterprise organizations are excluded from this beta. The external security server itself is another data destination. Treat the controls as defense in depth, not as a universal upload gate or an approval to transmit clinical records.

## Sources

- https://platform.claude.com/docs/en/manage-claude/api-and-data-retention
- https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/overview
- https://platform.claude.com/docs/en/manage-claude/inference-hooks-file-checks
