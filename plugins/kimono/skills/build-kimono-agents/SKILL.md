---
name: build-kimono-agents
description: Create, inspect, edit, test, publish, unpublish, or delete Kimono agents through the canonical Builder, including external MCP connectors, Cofre (vault) secrets and Agente grants, and one-Agente-per-client setups. Use when the user wants to change an agent's behavior, build a new agent, connect an agent to an external MCP server, manage the credentials an agent uses, test a draft, publish a verified draft, retire an agent, or inspect how an agent is configured.
---

# Build Kimono Agents

Resolve the exact agent before making changes with `agents_resolve`. Use
`agents_capabilities` to establish the current runtime identity, effective
permissions, and blockers. When the write scope is available, use
`agents_draft_get` to read the structured draft. These are the current MCP tool
names; use the names returned by the server's catalog exactly.

The user's current platform permissions, matching OAuth scopes, and resource
access govern execution. Tool discovery alone does not establish permission;
reconnecting cannot override a denied platform permission.

## Create or edit

- Use `agents_create` for a new agent and retain the returned agent and Builder
  thread IDs.
- To work conversationally on an existing agent, call `agents_builder_open`
  with its ID, then use the returned Builder thread with `turns_submit` and
  poll `turns_get` until terminal. This opens a new session and requires the
  current OAuth scope and edit access to that agent; continue with the returned
  thread instead of opening another session for each message.
- Use `agents_draft_patch` for typed blueprint changes and
  `agents_workflow_patch` for workflow changes. Read the current draft first
  and send its `baseRevision`; these tools reject stale concurrent edits.
- Use `agents_validate` and `agents_diff` after an edit, then read the draft
  again to verify the resulting state. These operations do not publish it.

When the requested change uses a Corpus, check authorized access separately
from the Agente's workflow configuration. `corpus_agent_access_list` and
`corpus_agent_access_grant` use the Agente-oriented Builder entrypoint and its
extra permissions. A grant alone does not add a Corpus to the workflow or
publish the Agente. Use `manage-kimono-corpora` for Corpus lifecycle, source
administration, source-bound file uploads, and the visible Corpus grant set.

## Connect an external MCP server

An Agente reaches an external MCP server through an `McpNode` in its workflow:
one node per server, configured per Agente. At runtime the Agente gets the
generic `mcp_list_tools` and `mcp_call_tool` tools, addressed by the node's
`connector` name.

- Add or edit the node with `agents_workflow_patch`. Its `data` takes `label`,
  `connector` (lowercase, unique within the Agente), `serverUrl` (public
  `https` URL without credentials), `transport` (`streamable-http`), `headers`,
  optional `allowedTools` (absent means every tool the server lists),
  `deadlineMs` (per-call limit; raise it for long-running server tools), and an
  `instruction` that tells the Agente when and how to use the server.
- Credential headers (`Authorization`, `*-Key`, `*Token*`, `*Secret*` and
  similar) never take a literal value. Reference the Cofre (vault) instead:
  `Bearer {{vault:name}}`, `{{vault:org:name}}`, or `{{vault:me:name.field}}`.
  The server injects the value; the model never sees it.
- For large or chained results, have the Agente pass `saveResultTo` to
  `mcp_call_tool` and forward the saved file to the next call with
  `{"$workspaceFile": "<path>"}` instead of copying the text through the model.
- Publishing validates the node: the URL must pass the platform's network
  checks, every referenced secret must exist and be accessible, be granted to
  this Agente, and list the URL's host in its allowed destinations. Read the
  rejection message; it names the node, header, and secret to fix.

## Manage Cofre secrets

The Cofre stores credentials owned by a person (`USER`) or the organization
(`ORGANIZATION`). Through MCP you manage metadata, sharing, Agente grants, and
audit; you cannot create, read, or rotate a secret's value. Ask the user to
create or rotate the value in the Kimono interface (Cofre), then continue with
its name.

- Use `vault_secrets_list` and `vault_secret_get` to find a secret, its field
  names, allowed destinations (`allowedHosts`), and the user's role on it.
- Set destinations with `vault_secret_update` (`allowedHosts` replaces the
  whole list). A secret without destinations is never injected into a request.
- Grant Agentes with `vault_secret_agent_grants_replace` after reading
  `vault_secret_agent_grants_list`; the call replaces the complete list. Prefer
  level `USE` (server-side injection). `READ` hands the value to the Agente
  through a tool; grant it only when the user asks for that explicitly.
  Targets are one Agente (`AGENT`), all of the owner's Agentes, or all of the
  organization's Agentes; the organization-wide grant requires an
  organization secret with destinations.
- Share with people or groups through `vault_secret_shares_replace` after
  `vault_secret_shares_list`, keeping at least one `ADMIN`. Personal secrets
  are not shared.
- Use `vault_secret_audit_list` to verify who changed, revealed, or granted a
  secret. Deleting a secret (`vault_secret_delete`) breaks every Agente that
  references it; check the grants first.
- Never ask the user to paste a secret value into a conversation, prompt,
  skill, or workflow field.

## One Agente per client

When a partner serves several end clients with the same capability, build one
Agente per client from a reference Agente instead of one Agente that switches
context.

- Keep a reference Agente with the shared workflow, `McpNode`, instructions,
  and skills. Read it with `agents_draft_get` and apply the same blueprint and
  workflow to each new Agente through `agents_create`, `agents_draft_patch`,
  `agents_workflow_patch`, and the skill tools; MCP has no duplicate operation.
- Put the client's identity, context, and rules in that Agente's instructions,
  skills, or authorized Corpora, never in shared secrets or another client's
  Agente.
- Decide per credential whether it is shared or per client. A credential
  shared by every client Agente can be one organization secret granted to each
  Agente (or to all of the organization's Agentes, with destinations). A
  credential that belongs to one client needs its own secret, granted only to
  that client's Agente.
- Give each client Agente a clear name that identifies the client, then
  validate, preview, and publish each one separately.

## Test

- Use `agents_preview` with a representative prompt and the intended
  `sourceKind` when the user wants to test a draft or published version.
- Poll `turns_get` with the returned identifiers until terminal and compare the
  final response with the user's acceptance criteria.
- Iterate through the structured draft patch tools when the preview does not
  satisfy the goal.

## Publish or retire

- Never publish, unpublish, or delete from an inferred intent.
- Proceed when the user has already explicitly authorized the exact agent and
  effect. Summarize the concrete change before execution; ask for confirmation
  only when the target or effect is not authorized. A host's mandatory tool
  approval remains separate from conversational authorization.
- Use `agents_publish` with the current `expectedSourceHash`,
  `expectedPublishedVersionId`, and `confirm: true`.
- Use `agents_unpublish` with the current `expectedName` and `confirm: true`.
- Use `agents_delete` with the current `expectedName` and `confirm: true`;
  set `forceDeleteDefault: true` only when the user explicitly confirms
  deletion of a default agent.
- Treat deletion as irreversible.

Do not bypass the Builder by editing raw storage, prompts, workflows, or
versions through another integration.

## Recover a failed edit

- `No approval received` without a Kimono error envelope suggests a host
  approval failure; the wording alone does not prove its origin or that Kimono
  received a call. Check the host's approval state and use any server diagnostic
  IDs to establish execution before claiming a rejection or applied edit.
- On transport failure, response-contract failure, or an error with unknown
  mutation outcome, read `agents_draft_get` and `agents_diff` before retrying.
  Compare the current draft and revision with the intended patch. If it was
  applied, verify it; otherwise use the current `baseRevision` for any remaining
  change. Never blindly resend a non-idempotent patch.
- Preserve the returned `code`, `requestId`, `operationId`, and `deploymentId`
  for troubleshooting. Follow `recovery` and `phase` when present; wait
  `retryAfterSeconds` for a retryable read. `reconcile_before_retry` requires
  reading the affected state before resubmission. A generic failure is not
  evidence of a size limit or rate limit.
