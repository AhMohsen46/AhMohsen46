Engineer with 10 years of experience in Rails and, lately, coding agents. Based in Cairo.

### Open source

- **OpenProject:** fixed two N+1 queries on the projects list, both merged
  - https://github.com/opf/openproject/pull/27684
  - https://github.com/opf/openproject/pull/27685
- **activerecord-import:** two fixes merged in 2020, for Rails timestamps and for `after_initialize` callbacks during validated imports
  - https://github.com/zdennis/activerecord-import/pull/691
  - https://github.com/zdennis/activerecord-import/pull/692
- **Interscript:** a year of merged work (2020 to 2021) on an open source Ruby transliteration library, 38 pull requests, mostly Arabic to Latin systems
  - https://github.com/interscript/interscript-ruby/pulls?q=is%3Apr+author%3AAhMohsen46+is%3Amerged

### How I build with agents

I use Claude Code for nearly everything I ship, usually four sessions in parallel, each handing work to its own sub-agents. The setup matters more than the prompts:

1. **Plan first.** One session reads the code and writes a plan. I correct the plan, because that is cheaper than correcting a diff.
2. **Give agents only the context they need.** CLAUDE.md files sit at each level of the codebase, and a hook adds the right domain docs to a prompt. When the docs don't answer a question, the agent asks the team and writes the answer back.
3. **Isolate the work.** Each implementing agent gets its own git worktree, writes the tests first, and opens a small pull request.
4. **Review with fresh eyes.** Sessions that did not write the code review it. After two of those rounds and a Copilot pass, the loop stops and a person takes over.
5. **Put the rules in code.** Anything that depends on the model choosing to comply is a suggestion. Hooks run before each action and block force pushes, merges, destructive SQL, deploys and commits that contain secrets. The hooks have their own test suite of 128 cases.
6. **Measure it.** Every agent pull request carries its cost, tokens and active time, typically $1.50 to $10. After a merge, an agent watches monitoring for problems the change may have caused.

I built this setup at ItsaCheckmate, where 40+ engineers used it on a Rails codebase of about 500k lines. AI-assisted commits there went from about 19% in May 2026 to 64% by September, and a person owned every merge. That code is private, so this is the write-up.

### Background

- Six years at ItsaCheckmate, a restaurant ordering platform that grew from about 3,000 to 35,000 locations on a near-100% SLA, from senior engineer to VP of Engineering
- Led the Rails 4 to 7 upgrade and the move from Delayed Job to Sidekiq on a decade-old monolith of about 500k lines
- Built the coding-agent platform its 40+ engineers used: agent roles, guard hooks enforced in code, a person reviewing every change

### What I work on

- **Coding agents in real codebases:** workflows, guardrails enforced in code, human review on every change
- **Integrations at scale:** POS and delivery platforms for 35,000 restaurant locations
- **Rails performance:** N+1s, background jobs, upgrades

Most of my work is in private company repositories.
