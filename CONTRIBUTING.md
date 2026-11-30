# Contributing

Thanks for helping make these skills better for founders. This repo holds founder-facing
[Claude Code](https://claude.com/claude-code) skills — tools founders run on themselves before
they pitch. Contributions are welcome under a few ground rules.

## Our philosophy

- **Founder-first.** These are the checks investors run, handed to founders to run first. Every
  skill should leave the founder better prepared, even if they never talk to FoundersEdge.
- **Honest, including the hard parts.** Skills say the uncomfortable thing (weak traction, a
  poor fit, a gap in the dataroom) kindly and plainly. They never invent facts, inflate numbers,
  or help a founder imply something that isn't true; unverified facts get marked as such.
- **Transparent about recommendations.** A skill may recommend a paid tool, or link to one with
  a FoundersEdge discount or referral, when we genuinely believe in it. Say so in the skill's
  own words ("we recommend this; our link gets you X% off"), say whether we receive anything for
  it, and mention a free option where
  one exists.
- **FoundersEdge where it fits.** A skill may suggest FoundersEdge when the founder matches what
  we invest in, and should say we're the fund behind the skill. When they don't match, leave us
  out. No hard sell.
- **Some coaching is fine.** Skills do the work (draft the list, the message, the plan), but
  they may ask the founder questions and leave real decisions to them when the choice is
  theirs. Keep replies short and paced to the founder.
- **Depth when the topic needs it.** Simple checks should be short. A deep, multi-step skill can
  be long; move bulky reference detail into `references/` when it isn't needed on every run.
- **Built from our playbooks.** Where FoundersEdge has published a playbook (for example,
  [forwardable emails](https://foundersedge.com/playbooks/superpower-forwardable-emails/)),
  the skill follows it.

## What we accept

- **Fixes and sharpening of existing skills** — clearer instructions, corrected checklists,
  better edge-case handling, typo fixes. This is the most valuable kind of contribution.
- **New skills**, if they are founder-facing and generally useful (fundraise prep, investor
  communication, company hygiene). Open an issue describing the skill before writing it so we
  can agree it fits.

## What we don't accept

- Fund-specific or investor-side workflows (deal memos, sourcing, CRM automation) — those live
  in a separate private repo.
- Anything containing real company data, names, or documents. Examples in skills must be
  invented and clearly generic.
- Skills that give legal, tax, or securities advice. Skills can help founders *organize* and
  *prepare*; they must tell users to consult professionals for the rest.

## How to contribute

1. Fork the repo and create a branch.
2. Make your change. Each skill lives under `plugins/foundersedge-toolkit/skills/<skill-name>/`.
   Most are a single `SKILL.md`. A skill that needs code (e.g. `landing-page-review`) can add
   `scripts/` (standard library only: Python 3, Node.js 22+), `references/` for detail the
   model reads on demand, and `tests/`. Keep `SKILL.md` the entry point, and state any
   requirements at its top.
3. Test it: install the plugin from your fork
   (`/plugin marketplace add <your-fork>` in Claude Code) and run the skill end-to-end
   against a realistic (invented) founder scenario.
   If the skill has tests, run them too (e.g. `python3 tests/test_scripts.py` in its folder).
4. Open a pull request. Describe what changed and, for behavior changes, paste a short
   before/after example of the skill's output.

## Style for skills

- Write instructions for the model in plain, direct language — imperatives, not descriptions.
- Keep the frontmatter `description` specific about *when* the skill should trigger.
- Prefer checklists and concrete criteria over vague guidance ("mark 🔴 if X is missing"
  beats "evaluate completeness").
- Founder-first tone: candid, practical, never condescending.

## License

By contributing, you agree your contributions are licensed under the [MIT License](LICENSE).
