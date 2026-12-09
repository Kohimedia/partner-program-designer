# Partner Program Designer

Designs referral, reseller, affiliate, and alliance partner programs for Malaysian agencies and software firms.

## What it does

Many Malaysian agencies and software firms grow through informal referrers, then formalise badly:
commission agreed in a WhatsApp message, attribution disputed, and a clawback discovered only
after a deal falls through. This skill designs partner types, eligibility, obligations,
economics, tracking, enablement, governance, and disclosure. It designs structure and variables;
it does not invent market commission rates or set client price.

## When to use

**Use when:**
- Launching a referral, reseller, affiliate, or alliance program.
- Formalising informal referrers before a dispute.
- Recruiting or tiering partners.
- A commission or attribution dispute needs a written structure.

**Do not use when:**
- The question is what to charge a client. Use `retainer-pricing-calculator`.
- The need is delivery scope. Use `project-scope-and-sow`.
- The user wants a binding contract. Refer to a lawyer.
- The ask is a recruitment-only or pyramid scheme; refuse.

Trigger phrases: "partner program", "referral commission", "reseller program", "affiliate
program", "formalise our referrers".

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

### Claude Code

```bash
git clone https://github.com/Kohimedia/partner-program-designer.git ~/.claude/skills/partner-program-designer
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/partner-program-designer.git ~/.config/opencode/skills/partner-program-designer
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/partner-program-designer.git ~/.agents/skills/partner-program-designer
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

Labelled sections: Program Summary; Partner Types; Eligibility and Obligations; Economics;
Attribution and Tracking; Enablement; Governance and Disclosure; Pilot Plan; Risks.

Worked example (fictional): **Bina Cloud Sdn Bhd**, a Malaysian software house selling SME
accounting automation, recruits accounting firms as referral partners. The figures are
illustrative design choices, not market benchmarks; finance must validate them against actual
margin.

| Element | Illustrative design |
|---|---|
| Partner type | Referral partner (accounting firm) |
| Reward basis | 15% of collected first-year subscription revenue |
| Cap | RM3,000 per closed deal |
| Payout timing | 30 days after the client's first cleared payment |
| Clawback | Reversed if the client cancels within 90 days |
| Disclosure | Commission and clawback stated in the partner one-pager |

Eligibility: active accounting practice, signed one-pager, no competing automation product.
Enablement: one demo, a product one-pager, a named partner manager. Pilot: five firms, 90 days,
measured on registered deals and activated clients, with a review to scale or stop. No partner is
paid for recruiting other partners.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 10/10 cases (mean score 96.6) on 2026-12-06.

## Regional notes

- RM, Malaysian dates, BM/EN. Confirm partner entities against SSM records where identity matters.
- Commission payouts and e-Invoice treatment are tax-relevant; do not assert treatment and
  confirm with a qualified accountant and current LHDN guidance.
- Partner contacts are personal data; minimise and handle PDPA-aware.
- Disclose commission and clawback in plain language; hidden terms are a trust problem, not just
  a legal one.
- The partner one-pager and agreement are discussion drafts for professional review, not legal
  advice.

**Portability notes (SEA):** currency, registry, tax, and contract law change by country. Keep
the structure; swap local references and have a local professional review the agreement.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
