# Vishwa — Product MCP Studio & Distribution Surface (BTC products)

Self-serve investor walkthrough: experience a BTC financial product (BTCvp) being made **agent-ready** — compiled into a machine-readable schema, approved by the product's own roles, published as a Product MCP — then interact with it from the distribution partner's side under a governed mandate.

**Live:** https://adenprosde2024.github.io/vishwa-btc-mcp-demo/

Flow (per internal story alignment doc, §3 Product Demo):
`DISCOVER → VALIDATE → EVIDENCE → POLICY → PREPARE → RECEIPT`

- **Tab 01 — Product MCP Studio:** BTCvp source package (view-only documents) → compiled schema with source references → PM + Risk sign-offs → MCP manifest (5 prepare-only tools incl. `get_evidence()`) → publish to registry. BTCvc appears as a registry card only, with its execution-layer boundary language.
- **Tab 02 — Treasury Agent:** you are an institutional treasury holding 120 BTC (96 idle). One plain-language chat: ask for your positions, ask to put idle BTC to work (agent discovers BTCvp and explains why it fits), subscribe any amount (**ALLOW** — positions update in-chat), try above the 10 BTC cap (**DENY — CAP_BREACH**), or ask "what if the evidence goes stale?" for the **DENY — EVIDENCE_STALE → refresh → re-plan** arc. Every decision receipted and exportable.

Language discipline: agents discover and prepare; Vishwa verifies; the distribution program and existing rails execute. No volume claims. Every component labeled PROTOTYPE / ILLUSTRATIVE / UAT.

Standalone fork — does not replace any earlier demo. No backend; open `index.html`.
