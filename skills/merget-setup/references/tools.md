# Setup tools: arguments and answers

Each tool below is `merget_<name>` on the `merget` MCP server. The tools
carry the names Merget's MCP server gives them; your agent may show them
under a prefix of its own. A success answers markdown for you in
`content[0].text` and the
document itself in `structuredContent`. A refusal is a result with
`isError: true` and no `structuredContent`, whose text is
`error <code> (HTTP <status>): <message>` followed by one `key: value` line
per detail. Read a detail's value from its line. A number, a boolean or
null stands bare (`retryable: true`; a bare `org_name: null` means the
organization has no name). A text, a list or an object is JSON inside a code
span: decode that JSON for the value, so `` org_name: `"Acme"` `` means the
name Acme and `` org: `"u-7d9b0c3e"` `` the slug u-7d9b0c3e. A value that
itself holds backticks gets a longer run of them as its delimiter; the JSON
is everything between the two delimiters. The same body, as plain JSON, is
in `_meta["merget.error"]` for a client that exposes it; many clients pass
only the text to the model: read the details from its lines. The table of
codes is in SKILL.md, "When a call is refused".

`org` is an organization's slug (`^[A-Za-z0-9_.-]{1,100}$`): the identifier
you pass, and the segment in Merget's URLs; name the organization to the
human by its `display_name` instead, and by the slug only when that is null.
It may be left out when this agent was approved for one organization or the
user belongs to exactly one; otherwise the call answers 400
`invalid_argument` with `orgs` listing their slugs and `organizations`
listing each as `{slug, display_name}`: ask the human which one by name, and
pass its slug. `repo` is a repository as GitHub names it, `owner/name`.

A call runs under a deadline: 20 s, 30 s for `merget_status`, a minute for
`merget_setup_wait` and for the tools that read GitHub live
(`merget_repo_settings_get`, `merget_repo_update`,
`merget_installation_sync`). A write that answers `timeout` may still have
happened: read the state before repeating it.

## `merget_status` — `merget:org.read`, read-only

| Argument | Type | Required | Meaning |
|----------|------|----------|---------|
| `org` | slug | no | read this organization only (403 `not_a_member` when the user is not one) |
| `repo` | `owner/name` | no | the repository you are working in (from `git remote get-url origin`); a step whose page is Merget's setup page links it with this repository, which the page turns on in the organization's default mode (`setup.enable_mode_default`, below). It looks nothing up; anything but `owner/name` answers 400 `invalid_repo` |

```json
{"identity": {"sub": "…", "handle": "octo", "agent": true, "client_id": "dcr_…", "consented_org": "u-7d9b0c3e", "consented_org_name": "Acme"},
 "scopes": ["merget:org.read", "merget:repos.write", "offline_access"],
 "orgs": [{"slug": "u-7d9b0c3e", "role": "member", "display_name": "Acme", "agent_access": true, "agent_scopes": null,
           "permissions": ["merget:org.read", "merget:repos.write"],
           "setup": {"state": "no_installation", "next_step": {"action": "install_github_app", "description": "…", "url": "https://sema.merget.ai/orgs/u-7d9b0c3e/setup?repo=acme%2Fweb&from=agent", "human": true},
                     "counts": {…}, "github": {…}, "access": {…}}}],
 "next_step": {"action": "install_github_app", "description": "…", "url": "…", "org": "u-7d9b0c3e", "org_name": "Acme"}}
```

`display_name` is what to call the organization (null when its owner set
none: then its slug is its name). Merget's own markdown labels the
organization with the name and the slug each in a code span,
`` `Acme` (`u-7d9b0c3e`) `` (the slug alone, `` `u-7d9b0c3e` ``, when there
is no name): take the name from this field, never from that label, and say
it as plain text, without the backticks and never as a link or markup
(SKILL.md, "Naming an organization"). `consented_org` is the organization this agent
was approved for (null: all the user's), and `consented_org_name` its
display name; the top-level `next_step` carries `org` and `org_name` the
same way. A refusal has no `structuredContent`: there the name is the
decoded JSON of its `org_name` or `organizations` detail line (above, and
SKILL.md, "Naming an organization"). `role` is the role an agent acts with there: always `member`,
whoever its user is, since an agent never acts as an owner. `permissions` is
what this token may do in that organization: its scopes within the owner's
cap, empty when agents are off there. `billing_hold`, on an organization
whose setup the agent may read, is null, or, while Merget starts no work
there:

- on the Merget plan, `{reason: "subscription_inactive", plan: "seat",
  settings_path}`: the organization is without an active subscription, grace
  period or exemption (its 14-day free trial has not started, or the trial
  or the subscription ended). No repository can be turned on until an owner
  starts the trial or, once it was used, subscribes (`merget_org_get`'s
  `billing.subscription.trial_available` says which; SKILL.md, "On the
  Merget plan"), and the top-level `next_step` says
  `subscription_inactive`, ranked before `enable_repository`;
- on a credit plan (Free, Team, Enterprise), once the
  organization has used its monthly credits, `{reason, plan, period, since,
  settings_path}`, and the top-level `next_step` says `credits_exhausted`.

`setup.enable_mode_default`, on a Merget that starts new organizations in
Agent mode, is `agent` or `queue`: the mode a first turn-on that names no
`mode` starts in for that organization, and the mode the setup page starts
on. A Merget that does not start new organizations in Agent mode leaves the
key out: read its absence as `queue`.

States and actions:
[setup-states.md](setup-states.md).

No tool connects GitHub. For `install_github_app` and `link_github`,
`next_step.url` is the organization's setup page in Merget's dashboard. Its
one button links the human's GitHub account if needed, installs Merget's
GitHub App (an owner's step) or connects an installation that already
exists, and, when the URL names a repository, turns it on in the
organization's default mode. Say which mode that is and what it does
(SKILL.md, "Queue mode", "Agent mode"), give the human that page, and wait
with `merget_setup_wait`.

## `merget_setup_wait` — `merget:org.read`, read-only

Waits while the human takes a setup step on Merget's setup page, so you need
not ask them to say when they are done. It reads Merget's own records every
two seconds, never GitHub, and returns as soon as the organization's setup
moves on (an installation connected, their GitHub account linked, a
repository turned on), or when `seconds` run out.

| Argument | Type | Required | Meaning |
|----------|------|----------|---------|
| `org` | slug | yes | the organization whose setup the human is taking |
| `state` | string | no | the `setup.state` `merget_status` last gave for it: a setup already past it answers `changed: true` at once |
| `seconds` | integer | no | how long to wait at most: default 25, at most 45 |

```json
{"changed": false, "waited_seconds": 25, "next": "call merget_setup_wait again"}
```

`changed: true` (`next`: `call merget_status`) means read the state again
with `merget_status` for the next step; `false` means nothing moved yet:
call it again while the human is still on the page. Stop waiting when the
human says they stopped, or after a few minutes with nothing changed, and
ask what they saw.

## `merget_installation_sync` — `merget:repos.write`

| Argument | Type | Required | Meaning |
|----------|------|----------|---------|
| `org` | slug | no | |
| `installation` | integer | no | one installation id; omit to sync every installation of the organization (that also needs `merget:org.read`) |

Answer: `{org, org_name, installations: [{installation_id, ok, installation?, repositories?, error?}]}`:
`org_name` is the organization's display name, what to call it (null: its
slug), and there is one row per installation: on success the installation
(`account_login`, `status`, …) and the repositories the human may see (`id`,
`full_name`, `enabled`, `mode`); on failure the error body. One that GitHub does not
answer within 50 s reads `timeout` while the others still answer. Marked
destructive: an installation GitHub no longer has is removed from the
organization (`installation_removed`). Re-checking is any member's, as the
dashboard's **Re-check** is; connecting and releasing installations are an
owner's, in the dashboard.

## `merget_repos_list` — `merget:org.read`, read-only

| Argument | Type | Required | Meaning |
|----------|------|----------|---------|
| `org` | slug | no | |
| `enabled` | boolean | no | only enabled (`true`) or disabled (`false`) repositories |
| `q` | string | no | part of the repository name |
| `installation` | integer | no | one installation's repositories |

Answer: `{items, next_cursor, policy_schema}`. Each item is a repository:
`id`, `full_name`, `default_branch`, `private`, `enabled`, `mode`,
`target_branch` (null = the default branch), `queue_label`, `agent_access`
(`off` | `findings` | `findings_and_graph`), `policy` (the customer view),
`paused_at`, `paused_by`, `pause_reason`, `viewer_permission`, and, where
Merget serves them, `agent_mode_enabled` and `first_enabled_at`.
`mode` is the mode the repository stores: `queue` or `agent`. `advisory` or
`autonomous` there is a retired mode the repository held before, kept only
until Merget moves it to Queue mode; never offer either (SKILL.md, "Queue
mode"). `agent_mode_enabled` says whether this Merget offers Agent mode
(absent reads as `false`). `first_enabled_at` is when the repository was
first turned on, null when it never was: a repository that was on before
keeps Queue mode on a turn-on that names no `mode`, unless it stores
`agent` (SKILL.md, "The mode a repository is turned on in").
`viewer_permission` is the human's GitHub permission on the repository,
`{pull, triage, push, maintain, admin}` as booleans, or null when Merget has
no current answer; every change re-checks it live. A repository whose agent
access is `off` is not listed to an agent.

## `merget_repo_settings_get` — `merget:org.read`, read-only

| Argument | Type | Required | Meaning |
|----------|------|----------|---------|
| `repo` | `owner/name` | yes | |

Answer: `{repo, policy, policy_schema, readiness}` — the repository document
as above, its customer policy and schema (the `merget-operate` skill), and:

| `readiness` field | Meaning |
|-------------------|---------|
| `modes` | `{advisory, agent, queue, autonomous}`, each `{ready, needs, recommended}`; read the entry of the mode the repository is in or will be turned on in, `queue` or `agent` (a Merget that does not know Agent mode serves no `agent` entry; `advisory` and `autonomous` are still served for older clients: never offer them). `needs` is what `merget_repo_update` would refuse turning the repository on, or moving one still stored in a retired mode to Queue mode, without (only ever `contents:write`, in both modes); `recommended` is `[{permission, reason}]`, never a refusal: `administration:read`, `actions:write` and `workflows:write` on the `queue` entry, `administration:read` alone on the `agent` entry. |
| `agent_mode_available` | whether this Merget offers Agent mode: offer it, and send `mode: "agent"`, only where this is `true`. Absent reads as `false` |
| `push_cost` | `{read, branch, required_checks, dismisses_approvals, required_approvals, latest_push_approval}`: what a push from Merget to a pull request's branch sets off on GitHub, read from the protection of the branch pull requests target (`branch`). `required_checks`: how many required checks run again on the new head; `dismisses_approvals`: the branch dismisses approvals when new commits are pushed; `required_approvals`: how many approvals a merge needs; `latest_push_approval`: the latest push must be approved by someone other than its pusher. With `read: false` the last four are null: the cost is unknown, never nothing. Only a Merget that starts new organizations in Agent mode serves it; absent otherwise |
| `installation` | `{id, account_login, account_type, status, repository_selection, permissions}`; `permissions` as last read from GitHub (`{}` until read) |
| `viewer_permission` | the human's GitHub permission on the repository, as above |
| `queue_enforcement` | `{status, reasons, …}`: `enforced` (GitHub makes manual merges follow Merget's order), `not_enforced`, `unknown` (not verified in the last ten minutes) or `not_applicable` (a repository still stored in the retired Advisory mode). It is about Queue mode's merge order: a repository in Agent mode has none (SKILL.md, "Agent mode") |
| `protection` | the target branch's required checks (`required_contexts`), required reviews (`required_reviews`), the strict up-to-date rule (`strict`, which caps batches at one pull request) and `required_linear_history`; null when unknown |
| `merge_methods` | `{merge_commit, squash, rebase, linear_history}` as GitHub allows them; `merge_methods_source` is `github` (read now) or `observation` (last seen) |
| `github_read` | `{ok, error, read_at}`: whether the live read worked. For an agent a reading is reused for up to a minute. |
| `checked_at` | when the document was composed |

## `merget_repo_update` — `merget:repos.write`

| Argument | Type | Required | Meaning |
|----------|------|----------|---------|
| `repo` | `owner/name` | yes | |
| `enabled` | boolean | no | turn Merget on or off for the repository. `true` on a repository that is off turns it on in the mode `mode` names. With `mode` left out it turns on in Agent mode where the repository stores `agent`, in the organization's default mode where the repository was never on, and in Queue mode otherwise (SKILL.md, "The mode a repository is turned on in"): send `mode` with it. It needs the App's Contents: write in both modes (409 `permission_missing` otherwise; `merget_repo_settings_get`'s readiness says) |
| `mode` | `queue` \| `agent` | no | the mode to turn the repository on in, or to move it to; on a repository already in that mode it changes nothing. `agent` only where `readiness.agent_mode_available` is `true` (400 `agent_mode_disabled` otherwise). A move from Queue mode to Agent mode can answer 409 `mode_transition_blocked` or `settings_changed` (SKILL.md, "Switching modes"). `queue` moves a repository still stored in a retired mode to Queue mode (Contents: write, as above). `advisory` and `autonomous` are refused 400 `mode_retired`, any other value 400 `invalid_mode`; nothing is changed |
| `target_branch` | string \| null | no | the branch Merget queues into; null resets it to the default branch |
| `queue_label` | string (1–100) | no | the repository's queue label (default `merget:queue`) |
| `resolution_scope` | `blocking` \| `all_findings` | no | shortcut for `policy.resolution_scope`; not together with `policy` |
| `policy` | object | no | a JSON merge patch over the customer policy (the `merget-operate` skill) |

Needs maintain or admin on the repository in GitHub, checked live against
the human's account (403 `github_permission_required`), and the
repository's agent access at `findings_and_graph`. `agent_access` is not an
argument: an agent sending it is refused (403 `session_required`). Answers
the repository as stored now, with `policy_schema`: read `mode` in it after
a turn-on or a change of mode.

Before turning a repository on or changing its mode, tell the human which
mode will result, what it does and what it lets Merget write (SKILL.md,
"Queue mode": Merget pushes fixes to pull request branches, creates and
deletes `merget/queue/` branches, and merges when a person asks; "Agent
mode": Merget can push a conflict repair to a pull request's branch after a
merge, creates no `merget/queue/` branch and never merges), and have them
confirm. A refusal such as 409
`permission_missing` or `repository_limit`, or 402 `subscription_inactive`,
changes nothing: a repository whose enable is refused stays off. A
`timeout` may still have turned it on: read `merget_repos_list` before
trying again.

In an organization on the Merget plan without an active subscription, grace
period or exemption, turning a repository on answers 402
`subscription_inactive` with `org`, `plan` (`seat`), `settings_path`,
`action: "enable_repository"` and a `message` worded for a member, as an
agent always acts as one: it asks an owner to start the free trial while
it is available (`Ask an owner of <Org> to start the free trial to enable
repositories.`), or to subscribe once it was used (`Ask an owner of <Org>
to subscribe to Merget to enable repositories.`). Tell the human what
`message` says, and an owner what it asks of them (SKILL.md, "On the
Merget plan"). That is the human's (SKILL.md, step 4); no tool starts it.
Turning a repository off is never refused for it, and repositories turned
on before the organization lost its subscription stay on, with Merget
starting no work on them until it is active again.

Every change to a repository's settings prepares its queued pull requests
again and voids a standing land request; sending the values already stored
changes nothing, and a change of an `agent` policy key alone prepares
nothing again (the `merget-operate` skill).

## `merget_docs` — `merget:org.read`, read-only

| Argument | Type | Required | Meaning |
|----------|------|----------|---------|
| `page` | string | no | a page id: `quickstart`, `repositories`, `repository-settings`, `branch-protection`, `github-app`, `agents`, `team`, `troubleshooting`, …; omit for the list |

Answer: `{page, markdown}`, or `{pages}` without `page`. The same pages as
the dashboard's Docs; 404 `doc_not_found` lists the ids.
