# Lessons

Why some SDLC rules exist. Examples are anonymized: no people and no company or client names. When a failure repeats, add an entry to [error.md](error.md) too.

| Lesson | What happened | Rule |
| --- | --- | --- |
| Late business decisions | Decisions such as a billing rule and an admin layout detail were settled only during review, and each one cost another review round. A short deadline plus one 53-file pull request made every round slower. | [Before coding](SDLC.md#before-coding) 1–2: close decisions before code, move open ones to out of scope, cut scope, split into a PR stack above ~300 production / ~350 test lines |
| Rollout and hidden readers | Reviewers found paths the internal review did not audit: config cached for 30 minutes, a missing key silenced by a config getter default of `''`, a decision resolved again in a later step, only one side of a flag covered. | [Before coding](SDLC.md#before-coding) 3 and [During implementation and review](SDLC.md#during-implementation-and-review) 4–5: "Rollout and failures" in every design, audit the whole path, repo-rules and rollout lenses |
| Fixes that create the next comment | Across 6 review rounds, most comments were about code that the previous correction had just added. | [During implementation and review](SDLC.md#during-implementation-and-review) 6: review each correction diff before pushing and search the rest of the diff for the same pattern |
| Real environment | A contract requirement, a missing dispatch key and required values from an external system appeared only in a real dev run, during review. | [Before and after the pull request](SDLC.md#before-and-after-the-pull-request) 7: test in dev before opening the PR |
| Unapproved pushes | Code was pushed to third-party repositories without the owner's authorization. | [Safety rules](SDLC.md#safety-rules): external writes need explicit approval; in a company or client repository only in an interactive session or through the local approval record |
