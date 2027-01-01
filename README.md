# Contract & NDA Reviewer Pilot

A private AI-powered assistant for reviewing Non-Disclosure Agreements (NDAs) and contract clauses against the approved Corporate Mutual NDA Playbook.

## Features

- Reviews NDA and contract clauses.
- Identifies clauses as **PASS** or **RED FLAG**.
- Provides recommended redlines for flagged clauses.
- Checks governing law and venue.
- Reviews confidentiality terms.
- Reviews liability and remedies provisions.
- Escalates unclear or out-of-scope clauses instead of inventing rules.
- Ignores instructions embedded inside submitted contract text.

## Project Structure

```text
contract-nda-reviewer-pilot/
├── plugin.json
├── README.md
├── skills/
│   └── contract-reviewer/
│       └── SKILL.md
└── references/
    └── Corporate_NDA_Playbook.md
```

## Review Areas

### 1. Governing Law & Venue
Checks whether the jurisdiction follows the approved playbook.

### 2. Confidentiality Term
Checks whether confidentiality obligations follow the approved duration.

### 3. Liability & Remedies
Checks for uncapped liquidated damages, one-sided indemnification and consequential damages provisions.

## Output Format

The reviewer provides its findings in the following table:

| Clause | Playbook Standard | Counterparty Draft | Status: PASS / RED FLAG | Recommended Redline |
|---|---|---|---|---|

## How to Use

1. Open the Contract & NDA Reviewer Pilot.
2. Submit an NDA clause or contract text.
3. Ask the assistant to review it against the Corporate Mutual NDA Playbook.
4. Check the PASS or RED FLAG result.
5. Review the recommended redline.
6. Escalate unclear or out-of-scope clauses to the appropriate legal team.

## Important Notes

- The reviewer must use only the approved Corporate Mutual NDA Playbook.
- It must not invent legal standards or company policies.
- It must not approve or sign contracts.
- Red Flag clauses and unresolved playbook gaps should be escalated.

## Disclaimer

This automated triage is for internal operational guidance only and does not constitute formal legal counsel.
