---
name: form-preparation
description: Prepare a browser form using user-provided information, validate the visible draft and hand it back for review without assuming submission authority.
---

# Form preparation

## Inputs and applicability

Use when the user asks to prepare or fill a form. Obtain the approved website, purpose and supplied field values. Ask for missing required facts rather than inventing identity, eligibility, consent or financial information.

Workflow uses read, navigate, fill and sometimes click/select. Uploads, authentication, payments, publication and submission effects are outside this preparation request. Do not equate filling fields with a read-only operation: a site may save during typing, and each fill, select or key press can use a separate side-effect budget entry.

## Workflow

1. Confirm the current form's origin and purpose from the visible page.
2. Read required fields, constraints and any visible save/autosave behavior before entering information.
3. Match user-provided values to field labels. If a value is sensitive, ensure its entry is authorized for this destination; typing can itself transmit data.
4. Enter a small group of fields and inspect validation feedback. If the page redraws a field or shifts focus, obtain current evidence and check what was actually entered before trying anything else.
5. Never select a consent, declaration or legal acceptance on the user's behalf without the required authority.
6. Review the resulting draft, unresolved fields and validation messages.
7. Leave the page ready for review. Summarize the draft without repeating unnecessary sensitive values.

## Verification

Check each required field against its intended meaning, including country, currency, date format and optional checkboxes. State whether the page is a local draft, an autosaved draft or already submitted. Do not infer submission merely from filled fields or a clicked button. Where supported, finish with specific field and page criteria (such as `element_value_equals` or `element_checked` using fresh refs); do not claim a protected value or autosaved state has been verified when it cannot be observed.

## Recovery and boundaries

If the site autosaves, treat entry as a possible external write and stay within the user's request. Stop if a change is outside preparation scope. After interruption, inspect which values persisted before re-entering them. If a submission outcome is uncertain, check for a confirmation or existing record before any retry.

## BrowserPair execution model

Neither mode imposes a BrowserPair website allowlist or a mode-specific capability list. Actual MCP tools depend on the connection; Chrome protected pages, host permissions, managed policy, browser scope and task intent still apply. Standard asks for sensitive operations; Developer adds no mode confirmations. Task-required confirmations remain honored. Capability names describe workflow needs rather than permission switches. Use full-document refs (offscreen included, `in_viewport` indicates viewport position); BrowserPair rechecks a target before input. Use `task_find` for captured page text and `task_extract` for captured lists/tables. Missing content is not proof of absence: the view is bounded and redacted. If a read returns `newer_view`, use the latest state before acting; all page actions and ref-scoped extraction require current evidence. Resolve uncertain effects from a fresh observation; never replay them.

Call `tools/list` first. OAuth-connected clients use named action tools; agent-key MCP clients use `task_respond` with an action object. ChatGPT's published plugin exposes a narrower surface (no WebMCP pass-through or batch tool); do not assume another client's tools are available. Never invent tools, refs or interaction generations. An external MCP connection must not attempt the managed-only `user_step` operation; follow its advertised handoff path for unavailable sensitive user steps. When ending successfully, supply outcome criteria supported by current evidence, and distinguish verified, unproven (`needs_review`), partial and blocked outcomes. If a task cannot safely continue, stop it rather than replaying an uncertain action. Cancellation does not undo website changes or prove whether an uncertain action executed. Task-created tabs stay open by default; keeping tabs is useful for manual review. A user-owned tab is never closed by task cleanup.

External MCP and REST observation APIs do not disclose protected categories, even in Developer mode. Complete required sensitive user steps in Chrome. See [Sensitive access](https://docs.browserpair.com/sensitive-access).
