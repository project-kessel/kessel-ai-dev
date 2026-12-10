# HyperShell dispatcher migration draft: Kessel and Gateway

**Status: preparation only.** This branch prepares dispatcher profiles for the two existing Kessel deployments. It does not enroll this repository in the dispatcher, publish or promote an image, change app-interface/GitOps, deploy anything, or authorize a cutover. No live resources were changed, and Rehor core is unchanged.

**Merge is a cutover action.** Both running legacy Python bots sync `main` and fail closed when these profiles select `runtime: opencode`. Before merging this draft, durably pause both legacy scalers and verify both deployments have zero replicas. Merely merging it while they run stops them on their next config sync.

## Scope and invariants

- Migrate `instance/kessel/agent/` (`devbot-kessel`, label `hcc-ai-kessel`) and `instance/gateway/agent/` (`devbot-gateway`, label `hcc-gateway-ai`). Enrollment is repository-wide, so both must be ready together. They share this repository, proxy, and memory-server, but keep separate instance IDs, Jira labels, boards, config paths, repo maps, MCP configuration, env presets, personas, and schedules.
- The deployed values come from the app-interface SaaS file `data/services/insights/kessel/kessel-ai-dev.yml` plus each legacy template's effective defaults. Only non-secret identity/routing values are copied into `env`.
- The legacy templates stay untouched: `deploy/template.yaml` (Kessel) and `deploy/gateway-template.yaml` (Gateway), including their KEDA `ScaledObject`s, NetworkPolicies, PostgreSQL sidecar, image parameters, and Slack secret wiring. Both app-interface targets use `ref: main`.
- Do not run dispatcher and legacy polling against the same instance at the same time.
- No secret values are committed or logged. Slack webhooks, Jira credentials, Git credentials, SSO credentials, and provider tokens remain deployment-owned.

## Deployed identity parity

| Setting | `instance/kessel` | `instance/gateway` |
| --- | --- | --- |
| Legacy template | `deploy/template.yaml` | `deploy/gateway-template.yaml` |
| `BOT_INSTANCE_ID` | `Oisín na Suthain-Shíor-Oibre` | `Matúš Čák Trenčiansky, Pán Siedmich Brán` |
| `BOT_LABEL` | `hcc-ai-kessel` | `hcc-gateway-ai` |
| Jira board | app-interface supplies `2379`, but the Kessel template does not pass it; profile omits `BOT_BOARD_ID` to preserve legacy behavior | `10850` (`BOT_BOARD_ID` in template and app-interface) |
| Backlog intake | `BOT_INCLUDE_BACKLOG=true` (app-interface overrides the template default) | `BOT_INCLUDE_BACKLOG=true` |
| Config path | `instance/kessel` | `instance/gateway` |
| Env presets | `node`, `go`, `slack`, `container-scan` | `slack` |
| Slack webhook (tier-2 `sandbox.env`) | `${{ secret('kessel-rehor', 'slack-webhook-url') }}` | `${{ secret('kessel-rehor', 'slack-webhook-url-gateway') }}` |
| Repo map | `project-repos.json` | `project-repos.json` |
| MCP | `mcp-atlassian` via deployment `JIRA_MCP_URL` | `mcp-atlassian` via deployment `JIRA_MCP_URL` |

The existing `project-repos.json`, `mcp.json`, personas, and `CLAUDE.md` content are preserved unchanged. The Kessel board ID configured in app-interface never reaches the legacy pod. This draft omits it to preserve legacy behavior rather than enabling sprint assignment during migration.

## Slack secrets

Both profiles use the existing Vault object confirmed by the owner. [App-interface !222700](https://gitlab.cee.redhat.com/service/app-interface/-/merge_requests/222700) maps its two webhook keys into the tier-2 Kubernetes Secret `kessel-rehor` and grants the dispatcher scoped access. Vault policy grants object-level read, so this object must not contain tier-1 credentials.

The app-interface change is **not yet deployed**. Before cutover, verify the ExternalSecret is Ready and the target Secret has the tier-2 label and both keys. Missing or unauthorized references fail closed.

Both webhooks exposed in earlier deployment output were rotated afterwards — **user-confirmed**, not verified here. The current Vault version, the ESO synchronization, and the legacy app-interface version pins still require verification without reading values; the masked screenshot (version 5, dated Nov 16) predates the rotation and does not by itself prove the current version holds the new credentials. The legacy templates and their pinned Vault versions remain untouched for rollback; verify those pins still point at credentials the team controls after the rotation, and rotate/update them on the rollback path if they do not.

## OpenCode routing

Both profiles select:

```yaml
runtime: opencode
provider: vertex
model: claude-opus-4-6
```

Evidence for this route:

- Both legacy templates use the Vertex proxy (`ANTHROPIC_VERTEX_BASE_URL=http://devbot-proxy:8443`, `EXECUTOR_ADDR=devbot-proxy:9090`), and both app-interface targets set `VERTEX_ALLOWED_MODELS` with `claude-opus-4-6`.
- The pinned dev-bot `config.json` uses `claude.model: claude-opus-4-6`, so this draft pins the model explicitly instead of relying on a workflow tier or provider default.
- The coordinator's packaged deployment config declares `claude-opus-4-6` under `vertex`; the profile loader accepts the runtime/provider/model shape.

**Native model roles are gated, not activated.** The requested Sol/Terra/Luna role split belongs to the `rehor-openai` route. The shared platform-frontend-ai-dev proxy target already declares an `OPENAI_ALLOWED_MODELS` map covering those models, and the shared dispatcher supplies a model-gateway URL, but none of that is evidence for this repository's legacy Deployment, runner image, or sandbox enrollment. At the pinned revision the packaged `rehor-openai` defaults declare Luna and Terra, not Sol; Sol also needs an instance `opencode-deployment.json` declaring it. This draft therefore does not reroute live traffic, does not broaden proxy permissions, and adds no per-model native agents. When the route is validated, use native subagents only for real roles (Sol for coordination/hard reasoning/review, Terra for implementation, Luna for bounded tasks) and keep the existing file-based personas as the single prompt source.

## Preflights

The upstream `jira-sprint` preset declares `gh-pr-status`, `gl-mr-status`, and `jira-sprint`. Both profiles declare the corresponding registered TypeScript preflights, with their instance label and `include_backlog: true`. Rehor #720 added optional blocked-retry pacing inputs; these profiles retain their defaults.

**Open parity gaps:**

- The deployed Python runner receives `BOT_JIRA_EMAIL` from a Vault-backed secret key, and its sprint/backlog scan uses it for the bot-assigned candidate pass. Rehor #678 / REHOR-278 supplies that identity to the dispatcher's preflight context without duplicating it in `instance.yaml`. The deployed dispatcher contains this change and references the same key; a representative live cycle must still confirm bot-assigned tickets are found.
- `gl-mr-status` reaches GitLab through the services-gateway `/gitlab` API route. Gateway's existing GitLab clone credentials do not prove that API routing, so it remains a cutover gate.

## OpenCode guidance and native agents

- `instance/*/agent/AGENTS.md` are verbatim copies of the existing instance `CLAUDE.md`. The coordinator's OpenCode project loader rejects a profile layer that has `CLAUDE.md` but no `AGENTS.md`, and OpenCode does not apply Claude instruction assembly. The original `CLAUDE.md` files remain untouched for Claude rollback.
- Personas remain file-based: the `jira-sprint` workflow selects `personas/<name>/prompt.md` from the repo key. Neither instance has a native delegation requirement, so this draft adds no `.opencode/agents` roles or duplicate persona prompts; inventing per-model agents would broaden tool reach without a real role.

## Schedules

The legacy `ScaledObject` windows are mirrored literally because the dispatcher implements KEDA cron-window semantics (`docs/scheduling.md`; `packages/agent-dispatcher/src/schedule.ts`):

| Profile | Timezone | Start | End | Legacy source |
| --- | --- | --- | --- | --- |
| Kessel | `UTC` | `30 3 * * *` | `0 0 * * *` | `deploy/template.yaml` KEDA (`30 3` → `0 0`, daily) |
| Gateway | `UTC` | `0 7 * * 1-5` | `0 0 * * 1-5` | `deploy/gateway-template.yaml` KEDA defaults (`07:00`–`00:00`, Mon–Fri) |

The dispatcher gates new sessions only; in-flight sessions drain after a window closes. Because the gateway end expression excludes Saturday and Sunday, the window opened on Friday remains active until Monday `00:00` UTC under KEDA semantics. The dispatcher evaluates the same literal expressions and reproduced that boundary; the expressions were intentionally not "corrected". No KEDA `ScaledObject` or warm-pool configuration is added for dispatcher-managed agents.

## dev-bot pin

`dev-bot` moves from the upstream base `150a350` to `8c7cfd2040e3adbae6c7dfb70b0138a1e4732ff7`, the Rehor `master` tip at validation. The previous draft pin was `3825f92`.

- `8c7cfd2` is current upstream `master` (`fix(preflight): accept comment ledger IDs`, #733 — a `fabric-review-queue` change this draft does not declare). It still contains everything the earlier pins provided: top-level profile `env` support (#668), registered TypeScript preflights, profile discovery with required `image`, KEDA-style schedule evaluation (#674), dispatcher-side bot Jira identity (#678), one-unit `instanceEnv` delivery (#679), the `f23332e` Grype bump, and the `3825f92` closed-controls fix (#730).
- Since `f23332e`, Rehor #703, #718, #724, and #729 improved candidate and classification handling in the declared preflights. Since `3825f92`, #732 changed error reporting and #733 updated `fabric-review-queue`. The declared preflight parameters and registry IDs remain compatible.
- The pin includes tier-2 `sandbox.env` secret rendering and delivery; both profiles now declare one tier-2 Slack webhook reference each (see [Slack secrets](#slack-secrets)).
- These profiles keep their settings in the explicit `jira-sprint` `with:` parameters and in `env`. The `instanceEnv` unit is an available delivery path, not a replacement, and none of the declared preflights consumes it yet, so no profile field changes with this pin.
- Moving the gitlink alone does not change the running image. The Kessel runner image must be rebuilt and published with this revision and the OpenCode V2 closure before dispatcher use.

## Validation performed

The validation harness ran against this checkout with the pinned Rehor revision `8c7cfd2` built from source in a separate worktree, and completed without error. The harness called the real `discoverAgentProfiles`, `validateConfig` against `createPopulatedRegistry`, and `isScheduleActive` implementations, plus the pin's own agent-dispatcher and preflights test suites. Results:

- exactly two profiles were discovered: `gateway` and `kessel`, with the intended identities, labels, config paths, image, env, and schedules; both resolve the `jira-sprint` workflow inside the pinned submodule, declare exactly one `sandbox.env` entry each (the tier-2 Slack webhook reference) and no `sandbox.egress`;
- both `sandbox.env` references rendered with synthetic stubs; missing keys, missing Secrets, tier violations, and non-literal references failed closed. No real secrets were accessed;
- each profile's `env` was read as the preflight settings unit and passed the dispatcher's non-secret name eligibility rules; Kessel's board ID remains omitted to preserve legacy behavior;
- `gh-pr-status`, `gl-mr-status`, and `jira-sprint` resolved with their effective parameters; `gh-pr-status` now also reports the new `blocked_retry_stable_identity: false` default (Rehor #720, historical parity), and `jira-sprint` keeps `interrupted_retry_minutes: 30`; the registry gained `renovate-discover`, `renovate-pr-status` (Rehor #689), and `obsint-cve-scan` (Rehor #698), which these profiles do not declare; the registered id set (22 ids) is identical at `3825f92` and `8c7cfd2`;
- Kessel boundaries passed before/at `03:30`, before/at `00:00`, and on Sunday;
- Gateway boundaries passed before/at Monday `07:00`, Tuesday `00:00`, Friday `23:59`, Saturday/Sunday inside the Friday-opened window, and Monday `00:00`;
- the Python instance loader read `runtime: opencode`, `provider: vertex`, the env presets, and resolved `model=claude-opus-4-6` for both profiles;
- PyYAML parsed both profile files and both legacy templates, and `git diff --check` was clean;
- upstream `main` advanced past the original draft base `803e0a4` to `e899534`, touching only `deploy/template.yaml` (readOnlyRootFilesystem revert and copy-home timestamp fix); the branch diff does not overlap it and the PR remains mergeable.

The app-interface audit was read-only: YAML parse and `git diff --check` on the existing SaaS file, no app-interface validation tooling. Live Jira, GitHub, GitLab API routing, memory-server, proxy, Gateway, OpenShell sandbox, image, Slack delivery, and full cycle behavior are **not** validated.

## Gates before cutover

1. **Dispatcher and image compatibility:** verify the deployed dispatcher supports these profile and preflight semantics, and build/publish a Kessel runner image containing the merged profiles and compatible Rehor revision with the OpenCode V2 closure. Confirm the configured `latest` tag resolves to that image and record its digest; recheck the mutable tag before cutover.
2. **Bot-assigned candidate identity:** run representative live checks that bot-assigned sprint/backlog candidates are found, or obtain an explicit owner decision that unassigned-only intake is acceptable. The deployed dispatcher contains Rehor #678 / REHOR-278 and references the shared Jira identity key.
3. **Services gateway and credentials:** configure the authenticated services gateway for Jira, GitHub, and GitLab API routes, complete the applicable security review (including REHOR-254), and verify `gl-mr-status` works for Gateway. Verify the ExternalSecret, target Secret, and webhook delivery as described above. If a dispatcher containing #732 is deployed, its preflight error text is unredacted and may contain sensitive details; protect log access. Preserve the legacy secret configuration needed for rollback.
4. **Model routing:** verify the existing Vertex `claude-opus-4-6` route works from both sandboxes. Only if the Sol/Terra/Luna split is adopted, declare Sol in an instance deployment config, confirm the shared allowlist/gateway for this image, add native agents only for real roles, and validate before changing `provider`/`model`.
5. **Schedule and isolation:** verify both profiles report off-schedule outside their windows, dispatch inside them, and never share instance IDs, labels, boards, sessions, or checkouts. Before merging this draft, durably pause both legacy KEDA scalers and verify both deployments have zero replicas; keep them paused through repository enrollment.
6. **Cycle checks:** resolve the no-board claim-ticket failure that can leave an assigned Jira issue without a memory task (dedicated core fix is draft Rehor #734, not yet merged). Run a no-work cycle for each profile (no sandbox starts) and one representative work cycle per instance in an approved test/canary context, including Jira lifecycle, repo cloning, PR/MR creation, feedback handling, and cleanup.
7. **Human review:** review the profile diff, identities, schedules, routing, image reference, and rollback readiness. GitOps/app-interface enrollment remains a separate change.

Do not enroll this repository in the dispatcher until the gates pass and an owner approves the cutover.

## Rollback

1. Remove this configuration repository from the dispatcher's configured repository list, verify discovery is gone, and drain both instances' in-flight sessions. Keep both legacy scalers paused.
2. Revert the OpenCode profile configuration on `main` so the legacy Python bots can sync a compatible configuration. Restore the prior known-good image if necessary.
3. Restore the prior app-interface/GitOps configuration and KEDA windows, then resume the legacy scalers. Confirm only one execution path is active per instance.

The legacy deploy templates are untouched, so no template rollback is required.

## Draft limitations

- No dispatcher enrollment, image publication/promotion, app-interface/GitOps change, deployment, Jira write, or live cycle.
- `jira-sprint` bot-assigned parity still requires representative live checks; native skills/commands, sandbox MCP, GitLab API routing, model routing, and Slack delivery are unproven; the current `latest` image predates this draft and is not ready for enrollment.
- Console Next PR #68 and HCC PR #121 are format/scope references only; this draft does not depend on their merge.
