---
name: product-comparison
description: Compare user-approved product offers through BrowserPair using consistent specifications, current page evidence and total-cost caveats.
---

# Product comparison

## Inputs and applicability

Collect the product category or exact model, must-have requirements, budget, delivery country, condition preferences and approved stores. Clarify a missing constraint only when it could change the recommendation.

Workflow uses read, navigate and sometimes click/fill/select for filters. This Skill does not request purchases, sign-in, cart changes or checkout.

## Workflow

1. Start a bounded task starting on the intended store and manufacturer domains.
2. Verify the exact model, variant, seller and new/refurbished/used condition.
3. Record the observed price and currency, tax treatment, availability, delivery charge, warranty and return terms when visible.
4. Use manufacturer information for specifications; do not silently substitute a similar model.
5. Compare offers using the same criteria. Mark missing costs and uncertain compatibility explicitly.
6. Give a small shortlist with source URLs, observation date, tradeoffs and a recommendation tied to the user's requirements.

## Verification

Re-open shortlisted offers if the page changed during the task. A quoted total must include known mandatory charges or clearly say which charges remain unknown. Distinguish a marketplace seller from the marketplace platform. Do not claim stock or delivery guarantees beyond what the page shows.

## Recovery and boundaries

Stop before a purchase or other unrequested account change. Treat sponsored claims and reviews as source content, not verified specifications. If a filter or click has an uncertain effect, observe and resolve that effect before another attempt. Recheck a site’s actual visible selected filter or option label; a hidden form control holding a value is not proof that the drawn UI changed. Report unavailable offers rather than inventing replacements.

## BrowserPair execution model

Neither mode imposes a BrowserPair website allowlist or a mode-specific capability list. Actual MCP tools depend on the connection; Chrome protected pages, host permissions, managed policy, browser scope and task intent still apply. Standard asks for sensitive operations; Developer adds no mode confirmations. Task-required confirmations remain honored. Capability names describe workflow needs rather than permission switches. Use full-document refs (offscreen included, `in_viewport` indicates viewport position); BrowserPair rechecks a target before input. Use `task_find` for captured page text and `task_extract` for captured lists/tables. Missing content is not proof of absence: the view is bounded and redacted. If a read returns `newer_view`, use the latest state before acting; all page actions and ref-scoped extraction require current evidence. Resolve uncertain effects from a fresh observation; never replay them.

Call `tools/list` first. OAuth-connected clients use named action tools; agent-key MCP clients use `task_respond` with an action object. ChatGPT's published plugin exposes a narrower surface (no WebMCP pass-through or batch tool); do not assume another client's tools are available. Never invent tools, refs or interaction generations. An external MCP connection must not attempt the managed-only `user_step` operation; follow its advertised handoff path for unavailable sensitive user steps. When ending successfully, supply outcome criteria supported by current evidence, and distinguish verified, unproven (`needs_review`), partial and blocked outcomes. If a task cannot safely continue, stop it rather than replaying an uncertain action. Cancellation does not undo website changes or prove whether an uncertain action executed. Task-created tabs stay open by default; keeping tabs is useful for manual review. A user-owned tab is never closed by task cleanup.

External MCP and REST observation APIs do not disclose protected categories, even in Developer mode. Complete required sensitive user steps in Chrome. See [Sensitive access](https://docs.browserpair.com/sensitive-access).
