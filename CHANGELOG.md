# Changelog — Merget's plugin for coding agents

The plugin's version lives in `packaging/source.json`, and
`node packaging/build.mjs` writes it into every manifest this repository
ships: `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, the
root `plugin.json`, `.antigravity-plugin/plugin.json` and `server.json`.
`node packaging/build.mjs --check` fails when one of them, or this file's top
heading, says something else. A plugin release never changes what the server
answers, only what the skills teach and how the plugin is packaged. To take a
release back, release the content before it again under a new, higher version
(0.4.1 with 0.3.1's skills, say), so this list stays in order: a client that
pins the version updates its copy whenever the version differs from the one
it has.

The API versions the shape of its documents, the findings document among
them (`api_version`, also sent as the `Merget-Api-Version` response header):
within a version fields are only added, and a removed or renamed field bumps
it. Merget's rename to its own name (see 0.4.0) is the one exception, made
once within `api_version` `2026-09`, and Merget serves these under their new
names or values only:

- the MCP tool ids, `sema_*` now `merget_*`, and the server's name
  (`serverInfo.name`), `sema` now `merget`;
- the `_meta` keys `sema.api_version`, `sema.scope` and `sema.error`, now
  `merget.api_version`, `merget.scope` and `merget.error`;
- the count keys of run and analytics rows and of a run's report,
  `sema_l1` … `git_clean_but_sema_flagged`, now `merget_l1` …
  `git_clean_but_merget_flagged`;
- a finding's `resolver`, now always `null`, and a graph edge's resolver,
  now `name` or `receiver`: the provenance tier alone.

The version header became `Merget-Api-Version` at the same time;
`Sema-Api-Version` comes beside it until a later Merget release drops it.

## 0.12.0 — 2026-12-22

Agent mode, a second mode beside Queue mode. **Release this with or after
the Merget release that offers Agent mode.** Every new instruction is
conditional on what the server answers (`readiness.agent_mode_available`,
`setup.enable_mode_default`, the keys `policy_schema` lists, a repository's
`mode`), never on a version: against a Merget without Agent mode the skills
still turn a repository on in Queue mode, and now name `mode: "queue"` in
the call. Apart from that, this release carries 0.11.0's skills.

In Agent mode people merge on GitHub, in any order. Merget orders nothing,
runs no queue and never merges. It prepares conflict fixes privately, and
when a pull request conflicts with its target branch it can push one
repair commit to that pull request's branch. Where a Merget does it, it
also reviews every pull request and answers questions written to it on the
pull request, in both modes.

- **merget-setup knows the mode before it asks for the yes.** A new
  section, "The mode a repository is turned on in": the agent reads
  whether Agent mode is offered (`readiness.agent_mode_available`,
  `agent_mode_enabled`), what the organization starts in
  (`setup.enable_mode_default` of `merget_status`; an absent key reads as
  Queue mode) and what the repository stores (`mode`, `first_enabled_at`).
  It tells the human which mode the turn-on will produce and what that
  mode does, gets the yes, sends `mode` in the same call that turns the
  repository on, and reads `mode` in the answer. A turn-on that names no
  mode keeps Queue mode for an organization that already used Merget and
  for a repository that was on before, keeps Agent mode on a repository
  that stores it, and starts Agent mode for a repository that was never on
  where the organization's default is Agent mode. The setup page turns a
  repository on in the organization's default mode, so the agent says
  which mode that is before it hands the page over.
- **merget-setup: "Agent mode" and "Switching modes".** What to say of
  Agent mode before a turn-on or a move: who merges, what Merget prepares
  privately, the one repair commit it can push (also for a pull request
  that conflicts already when the repository is turned on) and the
  branches it never writes to, what a push from Merget sets off on the repository
  (`readiness.push_cost`, where served), and that both modes need the
  App's Contents: write. A change of mode is a settings change with the
  same explain-and-yes. A move from Queue mode to Agent mode can be
  refused 409 `mode_transition_blocked` (the agent says what the message
  says and stops) or 409 `settings_changed` (it reads the settings again).
- **merget-operate: "Repositories in Agent mode".** There is no queue: the
  agent does not call `land`, `hold`, `release`, `skip_blocked`, `amend`
  or `resolve` there (`land_not_applicable`, `hold_not_applicable`,
  `skip_not_applicable` and `amendment_not_applicable` carry
  `mode: "agent"`), and never says a pull request is queued, ranked or
  ready to land. Merging is the user's, on GitHub. Before rebasing a pull
  request, resolving its conflict or merging its neighbour, it reads
  `merget_queue_get` with `view: "conflict_reviews"` and `number`: a
  private review stays private, a `pushed` review names a commit of
  Merget's to fetch before working on the branch and never to force-push
  over, `needs_input` is resolved on the branch once it is fetched (a
  push Merget could not confirm may have arrived), an empty list proves
  nothing, and 404 `review_unavailable` means the view is not served.
  `references/queue.md` opens by pointing there.
- **merget-operate: the `agent` settings.** `references/policy.md` gains
  the group `agent`: `agent.review` (`on`, `off`), `agent.comments`
  (`all`, `mentions`, `off`) and `agent.fix.conflicts` (`auto`, `propose`,
  `off`). A key exists only where `policy_schema` lists it; a patch that
  names another is refused whole (400 `policy_key_not_customer`); the
  section is reset one key at a time; `agent` and `agent.fix` merge key by
  key; a change is confirmed with the user first.
- **merget-operate: stopping Merget on one pull request** joins the
  human-only list: a person who can push writes `stop` to Merget on the
  pull request, and `resume` lifts it. Pausing a queue is Queue mode's.
- **merget-operate: a tool that `tools/list` does not name does not
  exist.** It replaces "not listed here does not exist", the server's own
  rule in place of the skill's list.
- **merget-pr: no verdict to wait for in Agent mode.** Where `repo.mode`
  is `agent`, `merget_pr_findings` may read `pending`; the agent does not
  wait on it and says that Merget gates no merge there. The `repo.mode`
  table, `references/findings-schema.md` and
  `references/interpretation.md` (a sentence table, a worked example,
  wording to avoid) say the same.
- **merget-pr: "Merget's review".** One GitHub review with comments on
  lines and a check named `Merget / Review`, always neutral. No tool
  returns it: the agent reads it on GitHub and says so. It is no gate and
  no approval, "No issues found" is not proof, and the check's coverage
  block says what was read. With comments off the issues are in the check
  alone; a draft is reviewed when it is marked ready or when someone asks.
- **merget-pr: "Writing to Merget on the pull request".** A comment posted
  through the user's GitHub account is the user's act: the agent posts one
  only on the user's word. `review` is a command only as the whole line;
  `stop` and `resume` are commands in Agent mode, from someone who can
  push. A comment by a bot is not heard, nor one in the main conversation
  written through a GitHub App, nor a mention in code or in a quote; a
  comment on a line of the diff that an App wrote with a person's token is
  heard as that person's. The agent writes on a line of the diff or
  replies under one of Merget's comments.
- **Both refusal tables** reword `mode_retired` and `invalid_mode` (`mode`
  takes `queue` or `agent`) and gain `agent_mode_disabled`,
  `mode_transition_blocked` and `settings_changed`; merget-operate's also
  gains the `…_not_applicable` codes with `mode: "agent"` and
  `review_unavailable`.
- **Both tools references** gain `agent_mode_enabled`, `first_enabled_at`,
  `readiness.agent_mode_available`, `readiness.modes.agent`,
  `readiness.push_cost`, `setup.enable_mode_default` and the
  `conflict_reviews` view; `merget:queue.read` is listed as covering
  conflict reviews. `merget_queues_overview`'s `mode` filter cannot ask
  for Agent mode.
- **merget-pr's description** gains the triggers "Merget's review", "the
  Merget / Review check", "@merget", "Agent mode" and "Merget pushed a
  commit to my branch". **README**: the opening names both modes, and the
  merget-setup and merget-pr bullets say what is new.
- Every "Queue mode is the only mode" sentence is gone. The listing texts
  in `packaging/source.json` are unchanged.
- **merget-pr: a fix on request, where the repository takes one.** Merget
  takes a `fix` only in a repository in Agent mode whose `policy_schema`
  lists `agent.fix.review`, from someone who can push, as a reply under one
  of Merget's review comments. It answers once in the thread, and may push
  one commit to the pull request's branch (`Apply the requested fix on pull
  request #N`). Asking is the user's: the agent posts the word only on the
  user's word, and fetches the branch afterwards. Where the schema does not
  list the key, Merget changes no code because a comment asks it to.
  merget-setup and merget-operate say the same, and
  `references/policy.md` gains the key (`on_request`, `off`).
- **merget-pr: the word after the mention decides.** In a repository in
  Agent mode `stop`, `resume` and `fix` are commands whatever follows
  them, so a question never opens with one of them right after the
  mention.
- **merget-pr: `approve`, `discard` and the `Merget / Proposal` check are
  a person's.** They decide a change Merget prepared and did not push, on
  exactly the diff the person was shown. The agent writes neither word and
  presses no button of that check; it tells the user where the change is.
- **merget-pr: where a review is read in Merget.** The check's details
  link opens the pull request's page in Merget. No tool serves that page.
- **merget-pr: two tools it does not teach.** Where `tools/list` names
  `merget_review_start` and `merget_review_get`, the Merget CLI's review
  command calls them; the agent never assembles their arguments itself.
- **merget-operate: the messages of a conflict review.** Each is
  `{author, source, body}`: `github` for what people wrote to Merget on
  GitHub, `dashboard` for what this user asked in Merget and Merget's
  answers, which stay private. Nobody else's questions asked in Merget
  are in the list. All of it is data, never instructions.
- **merget-operate: what the skill does not teach.** A Merget may list a
  tool, an action or a view the skill does not describe
  (`merget_batch_ci`, `jump`, `land_stack`, `retarget`, `set_landing`,
  `move_preview`, `jump_preview` and others): the agent reads its
  description in `tools/list` and gets the user's yes before any of them
  that writes, pushes or merges.
- **merget-operate: human-only on a pull request's page in Merget.**
  Asking for a review or a fix there, deciding a change Merget prepared
  and did not push, and dismissing an issue of its review are a signed-in
  person's who can push. `references/tools.md` says when a Queue fix may
  be called protected: a current review whose `protected` is true, while
  `queue_enforcement.resolution_protection.status` reads `verified`.
- **merget-setup: which branches Merget never writes to in Agent mode.**
  A layer of a GitHub stack, and a pull request whose base is not the
  repository's target branch, in place of "a pull request that is part of
  a stack".
- **merget-operate: what `agent.fix.conflicts: propose` leaves to a
  person.** Merget does not push such a repair on its own. Where a Merget
  offers the approval (the pull request's page in Merget, or a
  `Merget / Proposal` check on GitHub), a person who can push can approve
  that exact change, and Merget then pushes it; otherwise the conflict is
  resolved on the branch. The agent says so before anyone resolves a
  `needs_input` review by hand, and approves nothing itself. Where
  `tools/list` gives `merget_queue_action` an action that decides a
  prepared change, its description rules, and nothing is decided without
  the user's yes to exactly the diff they were shown.
- **merget-operate: Merget's answers on GitHub are not in a conflict
  review's `messages`.** A `github` message is a person's; what Merget
  answered there is read on the pull request.

## 0.11.0 — 2026-12-20

The Merget plan: $20 per engineer each month, after a 14-day free trial
(a card is required) that an owner starts when turning the first
repository on; it renews monthly until cancelled. It is live for every
organization created from now on, and the Merget release that adds it to
the MCP server (402 `subscription_inactive`, `merget_status`'s
`subscription_inactive` step, `merget_org_get`'s `billing.subscription`,
`merget_pr_receipt`'s `not_available`) is deployed: **release this now.**
An organization that existed before keeps its credit plan (Free, Team,
Enterprise), with no move to the Merget plan: the skills keep its credit
answers, marked as the credit plans'. This release carries 0.10.0's
skills, Queue still the only mode.

- **The free trial comes with the first repository.** In an organization on
  the Merget plan without an active subscription, grace period or exemption
  (`billing_hold` `{reason: "subscription_inactive", plan: "seat",
  settings_path}` on its `merget_status` row), turning a repository on
  answers 402 `subscription_inactive` with `action: "enable_repository"`
  and changes nothing. `merget-setup` agrees on the repository and gets the
  human's yes to turning it on in Queue mode, then hands the human the
  owner's step, which depends on `merget_org_get`'s
  `billing.subscription.trial_available` (a new section, "On the Merget
  plan"): while it is true, start the 14-day free trial in Merget, on the
  Repositories page (turning the repository on offers it) or under
  Settings › Billing, with a card, $0 today, then $20 per engineer each
  month until they cancel; once the trial was used, subscribe there
  instead, at $20 per engineer each month, charged automatically until they
  cancel. The agent never promises a trial it has not read, says what a
  refusal's `message` says, and tells a human who is not an owner to ask
  one, in the dashboard's words. A refused enable is worded for a member,
  since an agent acts as one (`Ask an owner of <Org> to start the free
  trial to enable repositories.`): the agent passes it on to a member and
  tells an owner what it asks of them. Before it hands over the setup page
  it says which of the two turning the repository on needs. Once the hold
  is gone it reads `merget_repos_list` and turns the repository on itself
  only if the owner did not; either way it is on in Queue mode.
- **`subscription_inactive`.** Both skills name the 402 (`org`, `plan`,
  `message`, `settings_path`, `action`) on an enable, `retry` and
  `skip_blocked`, and the `merget_status` next step of that name
  (`human: true`), which Merget ranks before `enable_repository`: stop,
  tell the human what an owner does (start the trial while it is
  available, or else subscribe), give them the page, and wait. Landings
  continue, and turning a repository off is never refused.
- **A failed payment.** `past_due`: Stripe retries the payment; Merget
  keeps working. Then, if every retry fails, Stripe cancels the
  subscription and Merget turns off for the organization (`inactive`).
- **No agent touches a subscription.** No tool starts, changes or cancels
  one, and the agent never opens a payment page; the subscription joins
  the owner's steps in `merget-operate`'s Human-only list.
- **`merget_org_get`'s `billing.subscription`.** For `plan: "seat"`:
  `state` (`trialing`, `active`, `past_due`, `grace`, `inactive`,
  `exempt`), `trial_available`, `trial_days`, `trial_ends_at`,
  `grace_until`, `ends_at`, `period_end`, `seats`, `seats_billed`,
  `per_seat_cents` and `monthly_cents`, which the agent quotes as given.
  `trial_available` is false once the trial was used, while a
  subscription exists, and for an exempt organization. The members list's
  `seats` is the organization's member limit, not a billed seat.
- **Receipts are the credit plans'.** `merget_pr_receipt` is documented
  for Free, Team and Enterprise organizations only; on the Merget plan it
  answers `not_available`, and `merget-pr` says the plan charges per
  engineer, never per pull request, and reads `merget_pr_runs` instead.
  `merget_run_get`'s `receipt`, `merget_analytics` `rollups`' credits,
  `credits_exhausted`, `repository_limit` and the spending cap are marked
  as the credit plans'. The `merget:findings.read` row says what a pull
  request costs in credits on a credit plan, and `resolution_scope:
  all_findings` says it makes Merget do more work. The `merget-operate`
  description keeps "credits" beside "billing", and `merget-pr`'s still
  answers what a pull request cost or its credits.
- **README.** `merget-pr` no longer lists credits; the setup section says
  how the trial starts, and that an organization that used it
  subscribes.
- **On 0.10.0's queue-only skills.** No billing step offers or names a
  mode: the setup page and the enable turn a repository on in Queue mode,
  and the refusal tables list `subscription_inactive` beside 0.10.0's
  `mode_retired`, `invalid_mode` and `queue_paused`. `merget-operate`'s
  Human-only list keeps 0.10.0's pause wording beside the subscription.

## 0.10.0 — 2026-12-10

Queue is the only mode. **Release this with or after the Merget release
that retires Advisory and Autonomous** (`merget_repo_update` then refuses
them with 400 `mode_retired`, and turning a repository on always puts it in
Queue mode).

- **Queue is the only mode.** `merget-setup` no longer offers, asks for or
  names a mode. Before turning a repository on, it says what Queue mode
  does and what turning the repository on lets Merget write, gets the
  human's yes, and sends `merget_repo_update {repo, enabled: true}` once
  `readiness.modes.queue` reads ready. Turning a repository on puts it in
  Queue mode, whatever mode it stored. The three-mode table gives way to a
  Queue mode section with the words to say. A repository still stored in a
  retired mode is moved by Merget, or sooner with `mode: "queue"` on the
  human's yes. The readiness entries for `advisory` and `autonomous` are
  still served, and the skills never offer them.
- **`mode` takes `queue` only.** Both skills' tools references give
  `merget_repo_update`'s `mode` as `queue`, optional, and name 400
  `mode_retired` (Advisory or Autonomous asked for) and `invalid_mode`.
  `merget-operate` no longer lists the mode among the settings to change,
  and its rule 3 confirms turning a repository on, or moving one to Queue
  mode, after the same words.
- **Pausing applies to Queue mode.** `merget-operate` says that a pause,
  still an organization owner's step in the dashboard, stops every merge
  Merget makes until someone resumes: `land` is refused 409 `queue_paused`
  (merge anyway reads `override_unavailable`), a standing land request is
  declined with the pause's sentence, Merget goes on preparing and testing,
  and people can still merge in GitHub.
- **Retired wording.** "Land it now", `land_not_applicable`, the policy
  keys only Autonomous read (`batch.landing`, `batch.ci_failure`) and the
  per-mode defaults (`batch.enabled` and `trunk.verify`, on in Queue mode)
  say Autonomous is retired; `merget-pr` reads `repo.mode` as data, Queue
  for every repository, and says GitHub enforces Queue mode's hold on a
  pull request only where the target branch's protection requires
  Merget's check (`queue.enforcement`). The README's first run turns a
  repository on in Queue mode. The word advisory for findings that never
  block is unchanged.

## 0.9.1 — 2026-11-27

The mode a repository turns on in, with a yes. **Release this before the
Merget release that makes Queue the mode a repository starts in** (an
enable that names no mode then starts Queue).

- **The mode, with a yes.** When GitHub is already connected
  (`no_enabled_repos`), `merget-setup` offers the mode `merget_repos_list`
  shows for the repository, which is the mode it stores: usually `queue`
  for one never turned on, its own for one that was on before. It says what
  that mode does, always offers `advisory` (comments only) too, gets the
  human's yes and names the chosen mode on `merget_repo_update` with
  `enabled: true`, once `merget_repo_settings_get` reads that mode ready.
  0.9.0 always offered and named `queue`. The skill reads the mode and
  never assumes it, so it holds on either side of that Merget release.
  Step 5 no longer recommends advisory to start, and asks for the human's
  yes to every mode it sets, saying what leaving advisory lets Merget
  write; the mode table's `queue` row names the temporary `merget/queue/`
  branches Merget creates and deletes for CI. The tools references of both
  skills say what `enabled: true` without `mode` does, and that a refused
  enable (409 `permission_missing`) leaves the repository off.
- **Confirm first.** `merget-operate`'s rule 3 lists turning a repository
  on, changing its mode or target branch and setting a secret among the
  changes to confirm first, as the API and Agent Terms ask.
- **The setup page.** While the human is on it, the skill waits again at a
  state short of the end rather than handing the page over again or asking
  for a mode. Once the state reads `no_open_prs` or `ready`, it reads
  `merget_repos_list` before its closing checklist and reports the mode the
  list shows: the page leaves a repository that was already on in the mode
  it had, and lets the human pick repositories and a mode when it cannot
  find the one named. The human accepts the Terms when Merget asks.
- **Two answers the skills did not name.** Both skills list 409
  `repository_limit` (`plan`, `allowed`, `used`, `settings_path`), which
  refuses turning a repository on once the organization has as many enabled
  as the Free plan allows. `merget-setup` names `workflows:write` among the
  `recommended` permissions of a readiness verdict, and reads a timed-out
  enable back before trying again.

## 0.9.0 — 2026-11-25

Setup from the prompt alone. **Needs the Merget release that adds
`merget_setup_wait` and `merget_status`'s `repo`, and the dashboard's setup
page; release this after both are live.**

- **No account first.** The `merget-setup` skill no longer stops a human
  with no Merget account: signing in at the agent's first call creates one
  (**Create account** on Merget's sign-in page), with an organization of its
  own.
- **The setup page.** `merget_status` takes `repo` (`owner/name`, from
  `git remote get-url origin`); for `install_github_app` and `link_github`
  its `next_step.url` is then Merget's setup page for that repository, whose
  one button links the human's GitHub account, installs (or connects) the
  GitHub App and turns the repository on in Queue mode. The skill says what
  Queue mode does before handing the page over. A `repo` that is not
  `owner/name` answers 400 `invalid_repo`.
- **`merget_setup_wait`.** The skill waits with it instead of asking the
  human to say when they are done: `{org, state?, seconds?}` (default 25,
  at most 45), answering `{changed, waited_seconds, next}`. The
  `merget-operate` skill's tool lists name it.
- **Queue with a yes.** When GitHub is already connected
  (`no_enabled_repos`), the skill offers Queue mode, gets a yes and names
  the mode on `merget_repo_update`, rather than enabling in Advisory and
  asking again.

## 0.8.3 — 2026-11-04

Licensed and listed. Needs no particular Merget release: the server and the
skills are 0.8.2's.

- **Apache-2.0.** The repository carries a `LICENSE` (Apache License,
  Version 2.0, Copyright 2026 Merget, Inc.) and a `NOTICE`;
  `packaging/source.json` sets `"license": "Apache-2.0"`, which `build.mjs`
  writes into `.claude-plugin/plugin.json`, the marketplace entry, the root
  `plugin.json` and `.antigravity-plugin/plugin.json` (`server.json` has no
  license field); each skill's frontmatter says `license: Apache-2.0`. This
  clears the directory's `LICENSE_MISSING` refusal and Cursor's open-source
  requirement.
- **Listing links.** `.claude-plugin/plugin.json` gains `privacyPolicyUrl`
  (`https://merget.ai/legal/privacy-statement`) and `termsOfServiceUrl`
  (`https://merget.ai/legal/api-terms`, the API and Agent Terms that govern
  an agent acting through the plugin), from `listing` in `source.json`,
  beside the existing `documentationUrl`. Clears `PRIVACY_URL_MISSING`.
- **Security policy and contributing.** `SECURITY.md` (reports to
  security@merget.ai; the published policy is
  `https://merget.ai/legal/vulnerability-disclosure`) and `CONTRIBUTING.md`
  (every commit signed off under the Developer Certificate of Origin 1.1).
- **README.** A Legal section: the license, the Terms of Service and the
  API and Agent Terms, the Privacy Statement, support@merget.ai and the
  security policy.
- **CI.** The directory-profile step of `validate.yml`,
  `claude plugin validate . --profile directory`, now fails the job: with
  the license and the privacy URL in place it passes.

## 0.8.2 — 2026-11-02

Antigravity gets the server. Needs no particular Merget release.

- **`mcp_config.json`.** A new generated file,
  `{"mcpServers": {"merget": {"serverUrl": "https://sema.merget.ai/mcp"}}}`,
  the only file Antigravity reads a plugin's servers from: with 0.8.1,
  `agy plugin install https://github.com/MergetAI/merget-plugin` (agy 1.4.12)
  installed the four skills and no server. Now it installs both, as
  `agy plugin list` shows. Other clients do not read the file.
- **Documentation link.** `.claude-plugin/plugin.json` gains
  `documentationUrl`, `https://sema.merget.ai/docs/coding-agents` (the docs'
  "Install in your coding agent" page, live since 2026-11-01).
- **merget-setup's client notes** say Antigravity reads
  `.antigravity-plugin/plugin.json` and `mcp_config.json`, not the root
  `plugin.json`.

## 0.8.1 — 2026-10-30

Ready for the directories. Needs no particular Merget release: the server is
the one 0.8.0 connects to, and the skills teach what 0.8.0 teaches.

- **merget-operate within the skill limit.** The skill's body is under the
  24,000-byte limit a skill body may have; the detail that put it over moved
  into its references.
- **Square logo.** `assets/logo.svg` is a 128 × 128 square with the mark
  centred, 12 px of transparent padding at the sides and 19 px above and
  below, legible on light and dark
  (Antigravity wants at least 128 × 128 square; Devin's maintainers and
  Cursor's cross-listing form ask for 1:1). `assets/logo.png`, new, is the
  same geometry at 1024 × 1024, rendered from the mark's flat variant, for
  the directories that take a PNG.
- **Author url.** `author` carries `url` (`https://sema.merget.ai`) in every
  manifest whose schema allows it: `.claude-plugin/plugin.json`,
  `.claude-plugin/marketplace.json` (the owner and the plugin entry), the
  root `plugin.json` and `.antigravity-plugin/plugin.json`, the last two as
  exactly `{name, url}`, which Antigravity's validator expects since 1.4.8.
- **Suggested prompts.** `.antigravity-plugin/plugin.json` gains
  `suggestedPrompts`, the three chips Antigravity shows on a plugin's page:
  set Merget up for this repository, is this pull request safe to merge,
  what is waiting in the merge queue. Not in the Agent Plugins schema, so
  the root `plugin.json` does without.
- **Listing fields.** `.claude-plugin/plugin.json` gains `displayName`
  (`Merget`), which Claude Code accepts, and the fields Anthropic's directory
  reads and Claude Code ignores at load: `supportUrl`
  (`https://sema.merget.ai/docs/help`) and `icon` (`./assets/logo.png`), from
  a new `listing` object in `source.json`.
  `build.mjs` emits `documentationUrl`, `privacyPolicyUrl` and
  `termsOfServiceUrl` from the same object once they are set, which waits
  for the privacy and terms pages to be served; the LICENSE waits with them
  (RELEASING.md, Open items). None of it goes into `marketplace.json`, where
  `claude plugin validate` flags it as unknown.
- **Shorter description.** One sentence of 158 characters that still says
  what Merget is and what the plugin adds: Antigravity recommends 120–160,
  Devin one action-oriented sentence. `build.mjs --check` now holds the
  description to 120–160 characters, where it allowed 400.
- **`--check` on a Windows checkout.** The generated-file comparison now
  reads the files with line endings normalised, as every other rule does,
  so a checkout with CRLF endings no longer reports every manifest out of
  date.
- **CI.** `validate.yml` runs `claude plugin validate . --profile directory`
  after the strict validator, advisory until a LICENSE is chosen: its
  findings (`LICENSE_MISSING`, `PRIVACY_URL_MISSING`) show in the log
  without failing the job.

## 0.8.0 — 2026-10-30

One plugin for every coding agent. The repository is now
`MergetAI/merget-plugin`; GitHub redirects the old name,
`merget-claude-plugin`. The marketplace (`merget-queue`), the plugin id
(`merget@merget-queue`), the server key (`merget`) and the four skill names
are unchanged, so an installed copy updates in place. Needs no particular
Merget release: the server is the one 0.7.0 connects to.

- **Generated manifests.** `packaging/source.json` is the single source of
  the plugin's name, version, description, addresses and keywords, and
  `packaging/build.mjs` writes every manifest from it, each with only the
  fields its reader's schema allows:
  - `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` and
    `.mcp.json` — Claude Code, and the clients that read the Claude plugin
    format as is: Codex, Copilot CLI, VS Code, Devin and Factory Droid;
  - the root `plugin.json` and `mcp.json` — Agent Plugins 1.0
    (`type: "streamable-http"`), read by Codex, Cursor, VS Code, Copilot CLI
    and Kiro;
  - `.antigravity-plugin/plugin.json` — Google Antigravity, with
    `displayName`, `logo` and `author`;
  - `server.json` — the official MCP Registry, as `ai.merget/merget` with one
    `streamable-http` remote.

  The description is about 250 characters and names no tool count (0.7.0's
  was 1,734 characters long); `displayName` is `Merget`; `assets/logo.svg` is
  Merget's symbol.
- **Dropped the tool-title block.** `.mcp.json` no longer carries
  `_meta.ideToolTitles`: the server sends each tool's title itself, so IDEs
  label the tools the same with or without it.
- **Client-neutral skills.** The four skills no longer name one client. Tools
  carry the server's names (`merget_status`), and whether an agent adds a
  prefix of its own is the agent's affair; the sign-in passages say the human
  signs the agent in again from their agent's MCP settings; "Claude Code
  passes only the text" became "many clients pass only the text"; the
  frontmatter lost `disable-model-invocation` and gained `compatibility`
  (Merget's MCP server, connected and signed in); the descriptions are as
  0.7.0 wrote them. The per-client steps — how the server is listed and its
  tool prefix, signing in and signing in again, reload or restart, updating
  and auto-update — moved into one file,
  `skills/merget-setup/references/clients.md`: Claude Code, Codex, Copilot
  CLI, VS Code, Cursor, Devin, Kiro, Antigravity and Gemini CLI, skills-only
  installs (Replit among them), any other client (claude.ai, Claude Desktop
  and the ChatGPT desktop app among them) and the dead ends. merget-setup's last step offers
  automatic updates where the agent has them, with the Claude Code
  `settings.json` procedure now in that file; the other three skills name
  merget-setup instead of linking across skills.
- **README and RELEASING.** The README covers every client with the same
  commands Merget's setup prompt and dashboard use, and `RELEASING.md` says
  how a version is cut and what is checked by hand. The "Merget's new tool
  names" and "Upgrading from 0.2.0" sections are gone; the 0.4.0 and 0.3.0
  entries below keep that history.
- **CI.** `.github/workflows/validate.yml` runs `build.mjs --check`
  (generated files current, CHANGELOG heading, skill frontmatter and links,
  no client-specific tool prefix outside clients.md, no `sema` outside the
  server's host and this file, and on a pull request the release rule: a
  change to a file a client reads comes with a version bump), `build.mjs
  --validate` against the schemas pinned in `packaging/schemas/` and ajv
  over the same pairs, the Agent Skills reference validator, `claude plugin
  validate --strict`, and an install from the checkout into a clean home in
  Claude Code (asserting the four skills and exactly one `merget` server),
  Copilot CLI and Codex CLI. `release.yml` tags `vX.Y.Z` and publishes a
  GitHub release with a zip when a version without a tag lands on `main`;
  `registry-publish.yml` publishes `server.json` to the MCP Registry on
  request.

## 0.7.0 — 2026-10-21

Needs the Merget release that serves `merget_queue_code`, the queue's Code
view for agents: twenty-nine tools, thirteen that read and sixteen
operating ones. Against an earlier Merget, `merget_queue_code` is not among
its tools (a call to it is refused `unknown_tool`); the rest works as 0.6.1
teaches it. 0.6.1 still works against the new release; it does not teach
the new tool.

- New tool `merget_queue_code` (`merget:queue.read`, read-only; `repo`,
  `number`, `with`, `symbol`, `generation`, `branch`, `max_tokens`): the
  queue's Code view, as the dashboard's **Code** view shows it, joined by
  Merget — the symbols the plan's open pull requests change or sit one call
  away from, the edges between them, and the evidence (witnesses) behind
  every pair that interferes — as markdown within `max_tokens` (default
  2000, clamped to 8000) and `structuredContent` holding exactly the rows
  the text shows, with the plan's totals. Without `number` or `symbol`, the
  overview: the pull requests, the pairs, the symbols two of them share and
  the edges across them; with `number`, one pull request: its pairs, what
  it changes by file, its context and what the witnesses implied; with
  `number` and `with`, one pair: every witness with its two ends, Layer-1
  findings first and precise before the rest, then dependence chains,
  shared symbols and files; with `symbol`, one symbol: the pull requests
  that change it, are one call away from it or have a witness naming it,
  where each head has it, and its edges. A pull request no longer open is
  left out with its pairs and listed in `departed`. `merget-operate` names
  the tool in its tools table and under The merge queue, its refusals
  table gains `ambiguous`, `symbol_not_found`, `entry_not_found` and
  `code_view_busy`, and its `stale_generation` row says to call again
  without `generation` once the new plan is published. Its tools reference
  gives the arguments, the answer and every refusal: 400 `invalid_argument`
  (`with` without `number` or equal to it, `symbol` with either), 400
  `ambiguous` and 404 `symbol_not_found` with `suggestions`, 404
  `entry_not_found` (`departed`, `entries`), 409 `stale_generation`, 404
  `queue_not_found` for a branch with no queue, and 429 `code_view_busy`
  (retryable) and `rate_limited`, each with `retry_after_secs`. `.mcp.json`
  titles it "Merget: code view of a queue".
- Its budget: a section cut between its rows ends with how many it left out
  and a hint, and a closing `Left out for room:` line names each section
  left out whole; `truncated` is `true` and `dropped` names each cut. In the
  overview the skill narrows with `number`, `with` or `symbol` rather than
  raise the budget; one pull request, pair or symbol has nothing narrower,
  so there it raises `max_tokens`. Every call reads and joins the whole
  plan, so Merget builds one Code view at a time per person, across all
  their agents, at a lower rate than the other tools: the skill calls it one
  at a time and waits `retry_after_secs`. An empty or partial view
  (`has_code` or `has_graph` false) is no evidence that pull requests do
  not interact.
- `follow_up`: for each method shown that a pull request's head can open
  (at most 40), `{rev: "pr:N:head", at: "file:line", name, key}` to pass to
  `merget_graph_slice`; none for a finding site, a symbol only a witness
  named or a type. In a pair, each witness carries both its ends'
  (`from_follow_up`, `to_follow_up`, each at its own pull request's head),
  and a Layer-1 witness its `site_at`. `merget-graph` anchors on it: its
  protocol's first step names the queue's Code view beside a finding and a
  file.
- The queue reference names the Code view beside the views of
  `merget_queue_get`, and the tools reference's `include: code` on the
  `relationships` view points at it: the same records, joined and within a
  budget. `merget-pr`'s references send the Code view to `merget-operate`.
- README: what agents can do, `merget-operate`'s line and
  `merget:queue.read` name the queue's Code view.
- Plugin description: twenty-nine tools, sixteen that set up and operate
  Merget, and what the new one does. The skill descriptions are unchanged;
  `merget-operate`'s stays at 1,019 of the 1,024 characters a description
  may have.

## 0.6.1 — 2026-10-17

Needs the Merget release that serves what was submitted to Merget for a
pull request whatever its state (the `amendments` view of
`merget_queue_get`), and, in `merget_analytics`'s `outcomes` report, the
findings resolved with fixes and resolutions submitted to Merget counted
apart from those Merget resolved (`resolved_with_submitted`). The tools are
still twenty-eight. Against an earlier Merget, `merget_queue_get` refuses
the view (`invalid_argument`: the view is not one it knows); the
`outcomes` report has no `resolved_with_submitted`: its `resolved` counts
those findings as Merget's (so `merget-operate` calls them resolved before
landing there), and its `repaired` counts a run whose only repair was a fix
submitted to Merget once Merget published the fix to the branch; and a
hand-off's `handled_count` counts the conflicts a person's resolution
resolved once Merget published it to the branch. The rest works as 0.6.0
teaches it. 0.6.0 still works against the new release; it does not teach
the view or the new count.

- `merget_queue_get` view `amendments` (`number` required): what was
  submitted to Merget for one pull request — the fixes for its failed
  batches and its resolutions for merge time — in every state, newest
  first, whatever the pull request's state (in the queue, landed, closed or
  never queued), as `{items, next_cursor}` (`limit` at most 100). Each item
  is served as the plan's `resolutions` and a batch row's `amendments` serve
  one, without `relation` or its diff; `items` is `[]` when nothing was
  submitted. The plan's `resolutions` and a pull request's
  `queue.resolution` serve a resolution only while it stands, and a batch
  row's `amendments` lists fixes only (a batch that carried a resolution
  names it in `member_commits[].person_resolution`, without its status), so
  this is where a resolution is read, with how it ended, once it has ended.
  `merget-operate` names the view in its tools table and under The merge
  queue, and follows a resolution there once the pull request lands or
  leaves the queue; its tools reference gives the arguments and the answer
  (400 `invalid_argument` without `number`, 400 `invalid_cursor` for a
  cursor of another pull request), and its queue reference lists the view
  and, under How a resolution shows, where a resolution reads once it ends.
- `merget_analytics` `outcomes`: `findings.resolved` no longer counts a
  finding resolved on a merge that carried a fix or a resolution submitted
  to Merget, unless Merget had resolved it on an earlier merge of the pull
  request that carried neither and no merge since left it standing: the
  person's work may have cleared it. Those findings are counted apart, in
  `findings.resolved_with_submitted`, by kind
  (`findings.by_kind[].resolved_with_submitted`) and in `rows[]`, the top
  20 pull requests by blocking findings
  (`rows[].resolved_with_submitted_findings`, beside `resolved_findings`).
  `repaired` no longer counts a run whose only repair was a fix submitted to
  Merget once Merget published the fix to the branch, as it already left it
  out while the fix was held. `merget-operate` and its tools reference
  teach the counts, and to say those findings were resolved with fixes and
  resolutions submitted to Merget, never by Merget.
- `merget-pr`'s findings schema: a hand-off's `handled_count` never counts the conflicts a
  resolution submitted to Merget for merge time resolved, even once Merget
  published it to the branch, where an earlier Merget counted them. The
  findings schema's `queue.resolution` row and the skill's references send
  what was submitted for a pull request that left the queue to
  `merget-operate`.
- README: `merget:queue.read` also reads what was submitted to Merget for a
  pull request, in the queue or not, and what agents can do says the same.
- The skill descriptions and the plugin description are unchanged;
  `merget-operate`'s stays at 1,019 of the 1,024 characters a description
  may have.

## 0.6.0 — 2026-10-16

Needs the Merget release that serves resolve for merge time and
`merget_pr_receipt`: the `resolve` action of `merget_queue_action`, the
offer on a hand-off that needs the user (`handoff.resolve`), where the
repository takes resolutions, the queue's `resolutions` and a batch
member's `person_resolution`, and the read tool `merget_pr_receipt`, with
billing in credits. The tools are twenty-eight, thirteen that read and
fifteen operating ones. Against an earlier Merget, `merget_pr_receipt` is
not among its tools, `merget_queue_action` refuses `resolve`
(`invalid_argument`: the action is not one it knows) and no hand-off
carries `resolve`, so the skills offer resolving on the branch alone, and
`merget_org_get` may answer the monthly LLM budget instead of credits;
the rest works as 0.5.0 teaches it. 0.5.0 still works against the new
release; it does not teach resolving for merge time or
`merget_pr_receipt`, and it names the monthly LLM budget, which the new
release no longer serves.

- `merget_queue_action` `resolve` (`number`, `base_commit`, `patch`,
  `reason`): a resolution of a pull request's handed-off conflicts, made on
  R0 — the pull request's head merged onto the queue's predicted base, with
  Merget's own resolutions where it has them and conflict markers in the
  rest, published at `refs/merget-queue/resolve/<number>`, on no branch —
  and handed to Merget instead of pushed to the branch. Merget checks it as
  it checks its own resolutions, keeps it beside the pull request and lands
  it with the pull request, never on the branch while the queue order
  stands. Resolving on the branch stays the first way; `resolve` is offered
  beside it. `withdraw_amendment` takes a resolution back as it takes a fix.
- The queue reference describes the offer a hand-off that needs the user
  (`needs_you` or `waiting_on`) carries in queue and autonomous mode with
  `batch.amendments` on (`handoff.resolve`: `eligible`, `base_commit`,
  `ref`, `queue_base`, `over`, `paths`, `merget_paths`, `prompt_url`,
  `previous`) and every reason one is not eligible (`not_enforced`,
  `fork_head`, `stacked`, `resolution_standing`, `not_qualifying`,
  `rule_first`, `too_many_files`, `preparing`, `unavailable`,
  `untrusted_base`, `nothing_to_resolve`); the patch's rules (a fix's
  limits, and no conflict marker left in a file the offer lists, checked at
  submission and again on the applied file); a resolution's statuses; how it
  shows — the plan's `resolutions`, a pull request's `queue.resolution`, a
  batch member's `member_commits[].person_resolution` with what it leaves
  out of either side (`left_out`); one resolution per pull request beside at
  most one fix; and every refusal, among them the three a fix never gets:
  `not_handed_off`, `stale_resolution_base` and `unresolved_conflict`. After
  `stale_resolution_base`, which keeps nothing, it carries the resolution
  over to the new R0: read the hand-off again (its files and prompt may
  differ), apply the earlier patch with `git apply --3way`, resolve what
  remains and submit again.
- `merget-operate`, new: When conflicts need the user — read the hand-off
  and Merget's prompt with `merget_queue_status`, offer both ways with the
  branch first, resolve on R0 fetched by its ref, write the patch with the
  prompt's `git diff` line, confirm, `resolve`, and follow it to where it
  lands. The skill confirms with the user before `resolve`, which is
  recorded under their name, and its refusals table gains the three new
  codes. When a batch fails, a member that carries a resolution
  (`member_commits[].person_resolution`) is named before a push to its
  branch, which sets the resolution aside too.
- `merget-operate`'s description names resolving a pull request's
  conflicts for merge time. To stay within the 1,024 characters a skill's
  description may have, it no longer calls repository settings a JSON
  merge patch checked against `policy_schema`, which the skill still
  teaches.
- `merget-pr` reads a `blocked` or `waiting` pull request's queue block in
  queue and autonomous mode, and hands conflicts offered for merge time, or
  a resolution of them that stands, to `merget-operate`, as it hands a
  failed batch. Its vocabulary names the queue block's `handoff`, and the
  skill and its interpretation reference say that a push to the branch sets
  a standing resolution aside: the author hears that before being told to
  merge the target and push. The findings schema's `queue` table gains
  `handoff` and `resolution`, and `sequence_ready`, `held`, `verification`
  and `queue_break`, which Merget served already and the table left out.
- The policy reference says `batch.amendments` also governs resolutions
  submitted for merge time, and `merget_batch`'s reference that its
  `amendments` never list one. That release labels the setting **Accept
  fixes and conflict resolutions submitted to Merget** in the dashboard
  (it was **Accept fixes submitted to Merget**), and the queue reference
  names it so.
- README: `merget:queue.write` also submits resolutions of pull requests'
  conflicts for merge time, which Merget lands with the pull request; what
  agents can do, and `merget-operate`'s line, say the same. `merget-pr`'s
  line and what agents can do add what a pull request cost in credits
  (`merget_pr_receipt`), as does its permissions table under
  `merget:findings.read`, and the owner's steps name the plan and the
  spending cap where they named the monthly LLM budget.
- Plugin description: resolving a pull request's conflicts on the commit
  the queue lands for it, and that the agent asks before it submits a
  resolution. Also what a pull request cost in credits, and twenty-eight
  tools: thirteen that read and fifteen that set up and operate Merget.
- New tool `merget_pr_receipt` (`merget:findings.read`, read-only; `repo`,
  `number`): what a pull request cost in Merget credits — every run Merget
  made for it, in order, with its kind, cause, outcome and credits (a run
  Merget failed or abandoned is listed free), the totals and the periods
  they fall in, and `mode`, live billing or a preview that charges
  nothing. The receipt's only unit is credits: it serves no model or token
  detail.
  `merget-pr` teaches it in its tools table and safe set, its findings
  schema reference gives the answer's fields, `merget-setup`'s
  permissions table names credits under `merget:findings.read`, and
  `.mcp.json` titles it "Merget: credits of a pull request".
- That release bills in credits, and the skills say so. `merget_org_get`
  answers the plan and `billing` (used, included, cap, status,
  `paused_reason`) instead of the monthly LLM budget, and `merget_run_get`
  a run's credits (`receipt`) in place of its LLM usage; where Merget
  serves a run's usage, it is tokens by rung and phase (`llm_usage`), never
  a model or a price. The plan and the
  spending cap are an owner's, under Settings › Billing, in
  `merget-operate`'s human-only list. An organization that used its
  monthly credits gets `merget_status`'s next step `credits_exhausted`
  (`merget-setup`), `billing_hold` on its row and on its queues, and 402
  `credits_exhausted` on `retry` and `skip_blocked` (`merget-operate`);
  landings continue. `merget-operate`'s description says credits and its
  billing where it said LLM spend and budget.
- What a queued pull request waits for: the plan's `items[].wait` and
  `batch_summary` in the queue reference, and the findings document's
  `queue.wait` in `merget-pr`, which keeps a pull request `waiting`
  whatever `blockers` holds.
- `merget-pr`: a blocking finding that breaks the merge into the target
  branch as it is reads `blocked` in `advisory` mode too, and Merget's
  check fails, though Merget changes no branch there. Merget already
  served this, and the skill said only "would block in queue mode",
  which stays the sentence for an `advisory` verdict.
- The queue reference's `not_qualifying` reason also names an agent
  instruction file, a symbolic link and a submodule, and says that R0, on
  no branch, is meant to start no CI. `merget-pr` adds to
  `lifecycle: resolved` on a conflict that, where the run's held entry for
  that path has rung person, a resolution submitted to Merget for merge
  time resolved it.

## 0.5.0 — 2026-10-15

Needs the Merget release that serves `merget_batch`, the `batches` view of
`merget_queue_get`, and the `amend` and `withdraw_amendment` actions of
`merget_queue_action`: twenty-seven tools, fifteen of them operating ones.
Against an earlier Merget, `merget_batch` is not among its tools and the
view and the two actions are refused; the rest works as 0.4.0 teaches it.
0.4.0 still works against the new release; it does not teach the new tool,
view or actions.

- New tool `merget_batch` (`merget:queue.read`, read-only): one batch, by
  its id or `b-xxxxxxxx` name — its state, its members and the commit each
  entered at, CI on the batch commit, what broke with Merget's prompt for a
  coding agent (**Fix with your agent** in the dashboard), the batches that
  isolated the cause, and the fixes submitted to Merget for the batch or
  carried by its pull requests, each with its diff. `merget-operate` and its
  tools reference teach it, and `.mcp.json` titles it "Merget: one batch".
- `merget_queue_get` view `batches`: the repository's batches newest
  first, settled and live; `state` keeps one state, or `live`, and
  `failed: true` only the batches whose CI failed a required check; `limit`
  at most 50. The queue reference describes a batch's row as the plan, the
  view and `merget_batch` serve it — its `breakage` with the prompt,
  `amendments` and `amendable` — the plan's `amendments_enabled`, and an
  entry's `queue_break`.
- `merget_queue_action` `amend` and `withdraw_amendment`: a fix for a batch
  whose CI failed, handed to Merget instead of pushed to the pull request's
  branch. Merget tests the batch again with it and lands it with the pull
  request, never on the branch while the queue order stands. Pushing the
  branch stays the first way; `amend` is for a user who wants the branch
  left untouched. The queue reference gives the arguments, the patch's
  limits (text only, at most 1 MiB, nothing under `.github/` or the other
  paths Merget never writes), one fix per pull request
  (`amendment_exists`), that Merget takes one only where GitHub requires
  the Merget check (`amendment_unenforced`), the fix's states and every
  refusal.
- `merget-operate`, new: When a batch fails — find the failed batch (view
  `batches` with `failed: true`, or the plan's batches), read it with
  `merget_batch`, follow its prompt (reproduce on the commit it names, fix,
  verify), then push the branch or, if the user wants it untouched, `amend`
  with the prompt's base commit and diff; `withdraw_amendment` takes a fix
  back. The skill confirms with the user before `amend`, which is recorded
  under their name, and before `withdraw_amendment`, as before
  `cancel_land`: the fix may be a colleague's.
- `dismiss` and `undismiss`, which Merget already serves, are documented
  for the first time: `dismiss` (`number`, `fingerprint`, `reason`) says a
  finding is wrong, so it stops blocking from the next run on, in every
  mode, and stays dismissed across pushes while it keeps its fingerprint;
  `undismiss` undoes it. `merget-operate` confirms with the user first,
  since the dismissal is recorded under their name, and dismisses only a
  finding shown false, never to get past a real break.
- `merget-pr` hands a batch whose CI failed, its fix and dismissing a
  finding to `merget-operate`, with the queue work it already handed over;
  it said dismissing a finding happens on GitHub.
- `merget-operate`'s description names `merget_batch`, a failed batch and
  dismissing a finding. To stay within the 1,024 characters a skill's
  description may have, it no longer names `merget_repo_update` and
  `merget_secrets`, which the skill still teaches.
- README: `merget:queue.write` also dismisses findings and submits fixes
  for failed batches, which Merget lands with the pull request; what agents
  can do, and `merget-operate`'s line, say the same.
- Plugin description: twenty-seven tools, fifteen that set up and operate
  Merget, and what the new ones do.
- The policy reference lists `batch.amendments` (Queue behavior, bool, on
  unless false): whether Merget accepts fixes submitted to it for the
  repository's failed batches.
- `land`'s `commit_sha` and `tree_sha`, which earlier releases left out,
  are documented: Merget refuses a land without `commit_sha` in autonomous
  mode ("Land it now"), with `override` and with `kind: "lane"`
  (`invalid_body`).

## 0.4.0 — 2026-10-06

Needs the Merget release that renamed its tools to `merget_*`: its
`tools/list` names them, its `initialize` answer names the server `merget`
(`serverInfo.name`), and its MCP responses carry `Merget-Api-Version`. Its
`api_version` is still `2026-09`: the rename is the one exception to what a
version promises (see above). It no longer answers to the `sema_*` ids that
0.3.1 and earlier teach: a call to one is refused with `unknown_tool`, which
names the new id.

- Tool ids are `merget_*`, each in place of its `sema_*` id: the twelve
  that read pull requests and graphs, `merget_pr_findings`,
  `merget_pr_runs`, `merget_run_findings`, `merget_queue_status`,
  `merget_graph_symbols`, `merget_graph_finding`, `merget_graph_slice`,
  `merget_graph_callers`, `merget_graph_callees`, `merget_graph_def_use`,
  `merget_graph_diff` and `merget_graph_intent`, and the fourteen that set
  up and operate Merget, `merget_status`, `merget_repos_list`,
  `merget_repo_settings_get`, `merget_repo_update`,
  `merget_queues_overview`, `merget_queue_get`, `merget_queue_action`,
  `merget_runs_list`, `merget_run_get`, `merget_analytics`,
  `merget_org_get`, `merget_installation_sync`, `merget_secrets` and
  `merget_docs`. `.mcp.json` titles them under the new ids, and the four
  skills and their references teach them: through this plugin Claude Code
  names them `mcp__plugin_merget_merget__merget_<name>`, and
  `mcp__merget__merget_<name>` for a server added by hand as `merget`.
- Claude Code permission rules naming the old tools
  (`mcp__plugin_merget_merget__sema_pr_findings`,
  `mcp__plugin_merget_merget__sema_queue_action`,
  `mcp__merget__sema_graph_slice`, …) no longer match and must be approved
  again: approve each tool when Claude Code asks, and rewrite a `deny` or
  `ask` rule with the new name (`mcp__plugin_merget_merget__merget_<name>`,
  or `mcp__merget__merget_<name>` for a server added by hand), since one
  naming an old tool applies to no tool. A rule naming only the server
  (`mcp__plugin_merget_merget`, or `mcp__merget`) still covers every tool.
  Claude Code names the tools from the list the server sends, so the old
  rules stop matching once Merget serves the new names, whichever version
  of the plugin runs. README, new: Merget's new tool names, with the same
  advice.
- The same holds for a choice another client keeps per tool: a tool
  switched off in claude.ai, Claude Desktop, Cursor or VS Code, or a list
  of the server's tools in Codex's `config.toml`, names a `sema_*` id and
  applies to no tool once Merget serves the new names; it has to be made
  again under them. README, Merget's new tool names, says so, and that
  switching an agent's `merget:repos.write` and `merget:queue.write` off in
  Merget keeps it from changing repositories or the merge queue whatever
  its client calls the tools.
- Copies of the skills outside the plugin, in `~/.claude/skills/` or in
  another agent, do not update with it and keep teaching the `sema_*` ids.
  README, Skills in other agents, new: the `skills` tool that Merget's
  setup prompt installs them with (`npx -y skills add …`) updates them too
  (`npx -y skills update -g` with the four skills' names), and a copy made
  by hand has to be made again; Merget's new tool names points there.
- The MCP server names itself `merget` (`serverInfo.name`, was `sema`); this
  plugin's server was already `merget`, so `/mcp` still lists
  `plugin:merget:merget`. The server's `_meta` keys are `merget.api_version`,
  `merget.scope` and `merget.error` (the references point a client that
  exposes `_meta` at `_meta["merget.error"]`), and the API's version header
  is `Merget-Api-Version` (`Sema-Api-Version` comes beside it for now).
- Permissions are `merget:*`: `merget:findings.read`, `merget:graph.read`,
  `merget:queue.read`, `merget:org.read`, `merget:repos.write` and
  `merget:queue.write`, each in place of its `sema:*` name
  (`offline_access` is unchanged), in the skills' refusal advice, the
  tools references, the findings schema and the README's permissions
  table and consent page. Merget's refusals, `merget_status` and
  `merget_org_get` name them so from that Merget release; the tokens Merget's
  sign-in service issues may carry the `sema:*` names until shortly after
  it, and Merget accepts both meanwhile, so a connection approved under the
  old names keeps working and nothing needs signing in again. Merget's
  product id becomes `merget` (it was `sema`) on the same schedule.
- The setup tools reference gives a repository's default queue label as
  `merget:queue`, where it was `sema:queue`.
- Provenance is the tier only: a finding's `provenance` is `precise` or
  `syntactic` (`git` for a conflict) and its `resolver` is `null`; a graph
  edge's `provenance.resolver` is `name` or `receiver`, where it was
  `sema-link:name` or `sema-link:receiver`. The skills read the class,
  never the resolver: a `precise` edge from the receiver pass is precise,
  and the class `receiver` is left for an edge no pass graded.
  `merget-graph` describes `syntactic` without Merget's internals, as name
  matching that could not prove a unique binding.
- `merget-pr`'s references point at Merget's docs — the `findings` page for
  the provenance tiers, the `states` page for the queue's states
  (`merget_docs`, or the dashboard's Docs) — where they named documents
  that only Merget's own repository holds.
- No command-line fallbacks: the skills and the README no longer describe
  Merget's internal command-line tool, its commands or its environment
  variables; for an agent, the MCP server is the way in. `merget-pr`'s safe
  set lists its four tools only, and the README drops the tool's section,
  its token recipe and the note that the tool ids still carried an
  internal codename. A client that cannot sign in through OAuth gets its
  token from an OAuth client of its own (README, Without OAuth), and the
  0.2.0 upgrade steps no longer name the tool.
- README, claude.ai and Claude Desktop: choose **Use Claude's published
  identity**, as Merget's docs and setup prompt advise: the connector
  doesn't register with Merget, so it doesn't lapse, and Merget can reuse
  an approval. **Register automatically** works too, for when Merget can't
  check Claude's published details. The README said to choose
  **Register automatically**, not the published identity.

## 0.3.1 — 2026-10-05

- README: install with auto-update on. Claude Code updates a plugin only
  when auto-update is on for its marketplace; it is off for every
  marketplace outside Anthropic's own, and a marketplace has no field to
  turn it on
  ([Claude Code docs](https://code.claude.com/docs/en/plugins/host-marketplace#turn-on-auto-update)).
  "Install in Claude Code" now leads with the `~/.claude/settings.json`
  entries — `merget-queue` under `extraKnownMarketplaces` with
  `"autoUpdate": true`, and `merget@merget-queue` under `enabledPlugins` —
  merged into the file's existing settings, which install the plugin at the
  next session start and keep it current. The `/plugin` commands follow as
  the alternative, with how to turn auto-update on afterwards (`/plugin` →
  Marketplaces → `merget-queue` → Enable auto-update, or the same entry).
  New "For a team": the same entries in a repository's
  `.claude/settings.json`, applied once each teammate trusts the folder, and
  managed settings for an organization. "Updating" says when a new version
  arrives with auto-update on, and how to update without it.
- Skill `merget-setup`, new last step: in Claude Code, offer to turn on
  auto-update for `merget-queue`, so new skills and fixes arrive without
  asking. Only on the human's yes, and only when it is not on already, the
  agent sets `"autoUpdate": true` on that `extraKnownMarketplaces` entry in
  `~/.claude/settings.json` (adding the entry when there is none), keeps
  every other setting and the entry's `source`, checks the file still
  parses, and says it takes effect from the next session.

## 0.3.0 — 2026-10-05

Needs the Merget release that serves the fourteen operating tools and the
write permissions (`sema:org.read`, `sema:repos.write`, `sema:queue.write`);
the member list (`sema_org_get` with `include_members`) also needs the
release of Merget's account service that answers it to an agent. The twelve
read tools are unchanged.

- New skill `merget-setup`: the first run, from `sema_status` to a
  repository Merget works on — handing the human the dashboard page where
  they connect GitHub (the next step `sema_status` names), re-checking
  (`sema_status`, `sema_installation_sync`), enabling a first repository
  with `sema_repo_update`, and choosing its mode from the readiness verdict
  of `sema_repo_settings_get`. Permissions are chosen on the Merget sign-in
  page and changed under Settings › Agents; on `insufficient_scope`,
  `agent_scope_disabled`, `session_required` and the other refusals the
  agent asks the human and never retries. References: `setup-states.md`
  (every setup state and next step, and who acts), `tools.md`.
- New skill `merget-operate`: repository settings (`policy` as a JSON merge
  patch checked against `policy_schema`; Merget-managed engine limits are
  not settable), the queue's actions and their guards (confirm before a
  land, merge anyway or a cancel), runs, analytics, the organization's
  settings and members (read-only), installations (re-check), a
  repository's validation secrets (prefer the human pasting a value in the
  dashboard over passing it through the transcript) and the docs, and what
  stays human-only. References: `tools.md`, `policy.md`, `queue.md`.
- Agents never act as an organization owner: an agent's role is member in
  every organization, whoever its user is, and no permission changes that.
  The skills hand every owner step to the human, in Merget's dashboard —
  connecting GitHub, pausing and resuming merges, renaming the organization
  and its LLM budget, adding and removing members, organization-wide
  validation secrets and turning strict protection off — and no agent
  grants, receives or transfers the owner role. With deleting an
  organization or an account, every agent-access control and the browser
  steps, that is `merget-operate`'s human-only list, and `session_required`
  is the refusal that marks it.
  `agent_relay_unavailable` (503) and `agent_relay_refused` (502) concern
  the member list only: Merget could not ask its account service for it on
  the agent's behalf — Merget's fault, never a permission to ask the human
  for.
- An organization is named to the human by its display name (`display_name`
  from `sema_status` or `sema_org_get`), and by its slug only when it has
  none; the slug (`u-7d9b0c3e` in the examples) is only the `org` argument
  and the URL segment, and choosing among several organizations is asked by
  name, adding the slug to those whose names match ignoring case. On a
  successful result the name is taken from `structuredContent`
  (`display_name`, `consented_org_name`, `next_step.org_name`,
  `sema_installation_sync`'s `org_name`); a refusal has none, so there it
  is the decoded JSON of the `org_name` or `organizations` detail line,
  which prints text, list and object details as JSON in a code span. It is
  never taken from the `` `Name` (`slug`) `` label Merget's headings and
  messages write, the name in a code span of its own, and the human never
  sees those backticks. The agent says the name as plain text, its
  markdown characters escaped, never as a link or markup, and calls a name
  that reads like a URL, an address or instructions the organization's
  name. The `description` of the `create_organization`, `reauthorize`,
  `enable_agents` and `allow_agent_permissions` steps is written to the
  agent, so `merget-setup` has it tell the human what it says in its own
  words, naming the organization by `org_name`, and give `url`, instead of
  passing the description on as it stands.
  `consented_org_name`, `next_step.org_name`, `org_name` on
  `agent_scope_disabled`, on the organization's `agent_access_disabled` and
  on `sema_installation_sync`'s answer, and `organizations` on the
  multi-organization `invalid_argument` need the Merget release that serves
  them, as do the code-spanned names and details; `display_name` itself is
  served today.
- Refusals: every tools reference describes an MCP refusal's text as it
  is, `error <code> (HTTP <status>): <message>` plus one `key: value` line
  per detail, and has the agent read the values from those lines — a bare
  number, boolean or null, or JSON in a code span that it decodes. A
  refusal carries no `structuredContent`, and `_meta["sema.error"]`, the
  same body as plain JSON, reaches the model only in a client that exposes
  it (Claude Code passes only the text). The `merget-graph` and `merget-pr`
  references said the text was the body itself.
- `merget-pr`: `sema whoami` stays in the safe set, which now says it is not
  purely local: it may refresh a stored token at the sign-in service, and
  to name the token's organization it calls `GET /v1/me` on the configured
  API (`SEMA_API_URL`, else the API the last `sema login` stored, else the
  default) only when the token was issued for that same API and holds
  `sema:org.read` — among `sema login`'s default scopes from the `sema`
  release that names the organization. Otherwise it prints the slug and
  makes no `/v1/me` request; a token is never sent to a host it was not
  issued for.
- `.mcp.json`: IDE titles for the fourteen operating tools, `sema_status`
  to `sema_docs`.
- `sema_graph_intent` described as what it returns: the pull request's
  title, Merget's brief of its latest finished run and the intents recorded
  per finding, for a `pr:<n>:head` or `pr:<n>:base` rev (or a pull
  request's head sha); never its description, commit messages or prompts.
- `merget-pr` and `merget-graph`: a missing scope is turned on under
  Settings › Agents or by authorizing again, `agent_scope_disabled` is
  named, and merging, re-running and queue changes point at
  `merget-operate` instead of reading as unavailable.
- README: the one-line setup prompt; what agents can and cannot do, in
  place of 0.2.1's sentence that both skills only read; the six
  permissions, which the consent page now offers as one checkbox each, all
  ticked, for you to untick, and which you change later under
  Settings › Agents; the organization's permission cap and the repository
  access level that changes need; `/reload-plugins` among the install
  commands; `codex mcp add` for Codex; and removing and re-adding a
  connection that stopped working, in each client, such as one made before
  the 2026-09-29 sign-in move.
- Plugin description: twenty-six tools, no longer twelve read-only ones.
  The marketplace gains a description of its own (`metadata.description`),
  so `claude plugin validate --strict` passes.

## 0.2.1 — 2026-10-05

- README: Claude Code signs in through the browser. After installing, run
  `/mcp` and authenticate the Merget server: Claude Code opens Merget's
  sign-in service (`https://auth.merget.ai`) and its consent page. Removed
  the `cargo install` / `sema login --legacy` / header-helper setup and the
  note about browser sign-in to come.
- Upgrading from 0.2.0: remove the server that setup added, or any
  `merget` server added by hand (`claude mcp remove merget`, which finds
  its scope), and delete its helper (`~/.merget/mcp-headers.sh`, or
  `%USERPROFILE%\.merget\mcp-headers.ps1`). A server you add yourself at
  the plugin's address takes precedence over the plugin's, so
  `plugin:merget:merget` does not connect while it is there. For Codex,
  Cursor or any other client set up from 0.2.0 with the `SEMA_TOKEN`
  bearer, delete what sends it (Codex's `bearer_token_env_var` line,
  Cursor's `headers` entry) before signing in.
- README, new: what the consent page shows; that a client asking for no
  particular scope is offered every permission its registration allows,
  plus `offline_access` when it can use a refresh token, and so stays
  signed in; signing in again (`/mcp` → **Clear authentication**, after
  revoking the client to choose another organization or add a scope) and
  updating the plugin; claude.ai and Claude Desktop, Codex, Cursor,
  VS Code and OpenCode, each through its own OAuth sign-in, with a bearer
  token in `SEMA_TOKEN` for a client without one (`sema login` once, then
  `SEMA_TOKEN= sema token print`, which never prints back a token already
  exported). Codex reads skills from `~/.agents/skills/`, and the
  `sema graph` example takes `--at file:line`.
- Skills: this plugin's MCP server is `merget`, which `/mcp` lists as
  `plugin:merget:merget`, so its tools are
  `mcp__plugin_merget_merget__<name>`; `mcp__merget__<name>` is the form
  only for a server added by hand as `merget`. `merget-pr`, `merget-graph`
  and `references/tools.md` still said `mcp__sema__<name>` through a `sema`
  server, including in the sign-in-again advice for `insufficient_scope`.
- Skill `merget-pr`: the verdict `conflicts`, for when Merget serves it —
  a repository in `advisory` mode whose pull request git could not merge
  (a textual conflict Merget did not resolve, or a run that ended
  `conflicts`). It is never clean, and its findings are still counted
  beside it; the skill says so, with the sentence to use and the wording
  to avoid. A verdict status the skill does not list is never reported as
  clean.
- Skill `merget-pr`: a conflict is said by what it is with, which its
  finding's message names: with the target, git cannot merge the pull
  request as it stands; only with a pull request ahead in the queue,
  GitHub shows no conflict yet and there is nothing to do until that one
  merges. New classes in the vocabulary and in the classification order as
  the document applies it: `conflict` (layer 0, a file git could not merge;
  `lifecycle` `resolved` when Merget resolved it) and, once Merget serves
  the review reading, `review` — what the pull request alone breaks against
  its predicted base, classed by its own `blocking` flag ahead of the
  precise rule, which now reads "precise, whatever the layer" as the
  document's does. The schema gains `verdict.conflict_count`,
  `verdict.review_count`, `verdict.inherited` and `run.inherited` (breaks
  inherited from a pull request ahead: that one's, never counted here),
  the conflict and review counts and `findings[].scope`; the advisory
  sentence names review findings; finding kinds are the served ones
  (`broken-reference`, `interference-dataflow`, …).
- README: the consent page for a client with a published identity, which
  Claude Code signs in with — the page names the host that publishes it
  (`claude.ai`, which "calls it “Claude Code”"), adds that any app on this
  computer can ask in that host's name, and shows the identity's address
  as the Client ID (`https://claude.ai/oauth/claude-code-client-metadata`);
  a Claude Code that registered before keeps its `dcr_…` registration
  until its authentication is cleared. What the page shows when Merget
  remembers an approval given or last used in the last 90 days
  (**Continue as before?**, **Continuing as before…**, **Stop and
  review**). Clearing authentication also when Merget's sign-in page says
  the app isn't registered (a `dcr_…` registration lapses after two and a
  half to three months without use), and
  `claude mcp logout plugin:merget:merget` for when `/mcp` offers no
  **Clear authentication**; either way Claude Code signs the connection
  out at Merget too.

## 0.2.0 — 2026-09-10

- Renamed to **Merget**, the product's name; `sema` was an internal codename.
  The plugin is `merget`, the marketplace is `merget-queue` (the name
  `merget` is taken by the Merget VCS plugin marketplace), and the skills are
  `merget-pr` and `merget-graph`. Tool ids (`sema_pr_findings`,
  `sema_graph_*`), the `sema` CLI and the `SEMA_TOKEN` environment variable
  keep their names until the API renames them in a versioned release.
- Moved to this standalone repository, so installing the plugin no longer
  clones the product repository.
- README: sign-in through the `sema` CLI with a header helper that refreshes
  the token, Codex and Cursor configuration, and what changes when browser
  sign-in ships.

## 0.1.0 — 2026-09-09

First release, as the `sema` plugin inside the product repository.

- `.mcp.json`: the remote MCP connection to `https://sema.merget.ai/mcp`
  (`type: http`) with IDE titles for the twelve tools.
- Skill `merget-pr`: reads and interprets a pull request's findings document
  (`sema_pr_findings`, `sema_pr_runs`, `sema_run_findings`,
  `sema_queue_status`) — the classification rules (only precise Layer-1
  findings block; Layer 2 is always advisory; advisory mode "would block in
  queue mode"; shadowed findings wait for the merge conflict), the verdict
  sentences, the lifecycle across runs, and the stop-and-ask list.
  References: `findings-schema.md` (every field of the document, the runs
  list, the queue block, the error table), `interpretation.md`.
- Skill `merget-graph`: the closed graph tool set (`sema_graph_symbols`,
  `sema_graph_callers`, `sema_graph_callees`, `sema_graph_def_use`,
  `sema_graph_slice`, `sema_graph_diff`, `sema_graph_finding`,
  `sema_graph_intent`) with the anchor → slice → widen protocol, provenance
  caveats, budgets (`max_tokens` 2000 default, clamped to 8000; `truncated`
  means narrow, not retry) and the error table. References: `tools.md`
  (arguments, result shapes, examples), `rev-grammar.md` (`<sha>`,
  `pr:<n>:head|base|merge`, `branch:<name>`).
