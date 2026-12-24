# Held: written, and not shipped

No client reads this folder: skills are the folders of `skills/`, and nothing under `packaging/` is part of what a client installs. Each file here is text for a Merget feature that this plugin does not present yet. It is kept beside the skills so that it changes with them, and so that turning it on is a move and a fill-in, not a new piece of writing.

| File | What it is | What it waits for | How it is turned on |
|------|------------|-------------------|---------------------|
| `merget-review.skill.md` | a fifth skill, `merget-review`: Merget's review of a change that was never pushed, through the Merget CLI's review command | a released Merget CLI with a name and a way to obtain it that this plugin can pin; Merget's own page on what is kept of a submission | move it to `skills/merget-review/SKILL.md`; replace the two `{{…}}` blocks (the program, the outdated-client sentence); add the skill to `SKILLS` in `packaging/smoke.mjs`, to the validator's count in `.github/workflows/validate.yml`, to `README.md` and `CHANGELOG.md`; run `node packaging/build.mjs --check` |
| `merget-operate-proposals.md` | a section for `skills/merget-operate/SKILL.md`: reading and approving a change Merget prepared and did not push, through `merget_queue_get` and `merget_queue_action` | the decision that a coding agent may approve a prepared change at all | paste the part under the rule into "Repositories in Agent mode"; add the view and the two actions to `references/tools.md`; name `approve_proposal` and `discard_proposal` in rule 3's list of confirmations |

Until a file is turned on, no skill, manifest or listing names what it describes as something this plugin does.

`node packaging/build.mjs --check` reads these files for the wording rules only (no client-specific prefix, Merget's own name); it does not read them as skills.
