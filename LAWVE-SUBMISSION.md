# Lawve.ai submission packet

Everything needed to fill the form at **lawve.ai/new/skill** (sign in with
the account that owns the `@ansvar-ai` connector listing). Prepared
2026-07-30.

**HOLD — submit only when every row below is CLOSED with evidence.**
Status as of 2026-07-30 evening (GTM plan §5 is the source list;
decisions/evidence live in Ansvar-Architecture-Documentation):

| # | Prerequisite | Status | Evidence |
|---|---|---|---|
| 1 | SIS corpus rebuild + re-pin + live pinpoint probe + attribution-gate verdict (+ ceiling-denominator re-pin) | **OPEN** — rides the next release wave | WQ [`sis-standards-source-url-pinpoint-code-shipped-both-halves`](https://github.com/Ansvar-Systems/Ansvar-Architecture-Documentation/blob/main/backstage/ingest/curated-work-items/sis-standards-source-url-pinpoint-code-shipped-both-halves.json) |
| 2 | Stripe money-matrix UAT (annual, multi-item removal, duplicate-sub, refund, dispute) | **CLOSED** | [ansvar-ai#607](https://github.com/Ansvar-Systems/ansvar-ai/pull/607) — five legs green vs the prod webhook; live endpoint event-selection verified; evidence `~/ansvar-artifacts/sis-residual-uat-2026-07-30/` |
| 3 | Terms-vs-SIS-§3.2 reconciliation | **CLOSED** — recorded founder reading | [decision record](https://github.com/Ansvar-Systems/Ansvar-Architecture-Documentation/blob/main/docs/decisions/2026-07-30-iso-skill-launch-gates-decisions.json) (addendum); ADR-077 §6 carries the pointer. The repo public flip this once gated has happened. |
| 4 | Gate-message + ceiling-refusal rendering in real clients (claude.ai, Claude Code, Copilot) | **OPEN** | — |
| 5 | Free-signup admission check for skill-driven individuals | **OPEN** | — |
| 6 | Workflow-engine proof | **CLOSED as omission** — the skill deliberately makes no workflow-engine claim (GTM §2); nothing to prove | [skill PR #1](https://github.com/Ansvar-Systems/iso-standards-expert-skill/pull/1) (disposition P1-8) |
| 7 | Machine-seat claims scoped to served reality | **CLOSED as scoped** — the copy states only the ratified Terms seat model (individual or machine-identity holder) and says self-serve assignment is NOT yet live (sales-led today); the self-serve beat waits for arming | [Terms §4](https://github.com/Ansvar-Systems/Ansvar-Architecture-Documentation/blob/main/docs/legal-pages/standards-addon-terms.md) · WQ [`standard-seats-arming-checklist`](https://github.com/Ansvar-Systems/Ansvar-Architecture-Documentation/blob/main/backstage/ingest/curated-work-items/standard-seats-arming-checklist.json) |
| 8 | SIS UAT timer green on the day of submission | **OPEN** — check day-of | OC feed [`sis-uat-heartbeat`](https://github.com/Ansvar-Systems/ansvar-ai/blob/main/e2e/scripts/run-sis-uat.sh) (Console: Freshness → sis-uat) |
| 9 | §3.4 on this channel | **CLOSED — recorded founder reading (2026-07-31)**: text-only/designation-only listing copy complies when it carries the exact designations and links to a logo-bearing page (every listing links the README and ansvar.eu/standards, both logo-carrying); showing the rendered logo remains preferred where the platform renders images | [decision record addendum](https://github.com/Ansvar-Systems/Ansvar-Architecture-Documentation/blob/main/docs/decisions/2026-07-30-iso-skill-launch-gates-decisions.json) |

## Form values

| Field | Value |
|---|---|
| **Upload** | This repository's files: `SKILL.md`, `README.md`, `LICENSE` (the README renders as the listing body — it carries the SIS logo image and the exact product designations, satisfying licence §3.4 on this channel if the image renders; verify the RENDERED listing per hold row 9, and if Lawve strips images the listing needs the D5 SIS confirmation first) |
| **Skill name** | `iso-standards-expert` |
| **Description** | See below |
| **Category** | Compliance |
| **Jurisdiction** | International (fallback: EU) |
| **Language** | English |
| **Visibility** | Public |
| **License** | CC BY 4.0 (the picker defaults to AGPL 3.0 — change it) |

## Description (paste)

> Cited clause-level support on SS-EN ISO/IEC 27001:2023, SS-EN ISO/IEC
> 27002:2022, SS-EN ISO/IEC 27005:2024, SS-EN ISO/IEC 42001:2026 and
> SS-ISO/SAE 21434:2021: ISMS requirements, control guidance,
> risk-management steps, AI-management-system requirements,
> automotive-cybersecurity work products — standard text reproduced under
> licence from SIS (Swedish Institute for Standards), fetched live
> through the Ansvar Gateway MCP connector (ISO Standards add-on, per
> standard, works from the free plan) and quoted verbatim with SIS's
> attribution on every excerpt. Only selected parts of the standards are
> displayed, never the complete standard; certification-grade work
> requires the official publication from SIS (www.sis.se). Accounts
> without the add-on get the labelled SCF cross-reference lane. Never
> answered from model memory.

## Positioning notes (not form fields)

- Check at submission time whether any Lawve skill covers ISO management
  standards; as of the 2026-07-19 CRA sweep (203 skills) none did —
  likely another first-in-category listing.
- The licence story is the differentiator AND the constraint: the listing
  copy must never promise complete-standard access. The description above
  is written inside that boundary — do not "improve" it with
  comprehensiveness claims.
- Their Skill Security Auditor checks prompt injection, hidden
  instructions, credential exposure, data exfiltration. The Ground rules
  address each (tool-output-as-data, lookup allowlist, data-minimisation,
  no traversal / no ceiling-retry / no account rotation).
- Connector cross-link: after listing, link the skill from the
  `ansvar-gateway` connector page.

## After acceptance

1. Update the Work Queue item — close the submission leg.
2. Watch the listing's security-audit badge; fixes go to this repo AND
   the ansvar.eu mirror (`ansvar-ai` repo, `public/skills/`).
3. Announcement rides the launch-wave changelog entry (D4: all channels,
   one wave), not a separate beat.
