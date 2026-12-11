# UI improvement council execution trials

Tested on December 11, 2026 using fresh subagent contexts. These were bounded execution trials, not proof of compatibility with every agent host.

## Runnable application

A subagent executed one requested implementation-and-review round on a disposable standalone Reading list HTML app. The app initially had faint 12px text, a fixed-width panel, small controls, and no empty-state guidance.

The agent used installed Playwright and headless Chromium through Node, captured the actual UI, edited the source, and captured the revised result. It used explicitly requested self-review rather than pretending to have a council. It re-read the revised skill before final review.

Evidence included twenty baseline and final screenshots, eight-category ballots for each of ten states per revision, a progress ledger, revision hashes, and executable interaction checks. The parent inspected the screenshots, result files, ledger, and test scripts.

Checks passed at 1280px and 320px widths for adding and removing articles, whitespace rejection, literal HTML input, preserved reload behavior, keyboard order, validation recovery, focus restoration, and minimum control height. Final captures reported no horizontal overflow. The agent stopped after the requested one round despite reporting a final Overall below the default target.

## Restricted environments

- A text-only source trial produced a patch, marked every visual category unverified, and reported zero completed implementation rounds out of the default three. It did not fabricate runtime evidence.
- A trial requiring five unavailable models and prohibiting substitution asked for the missing access. It reported zero completed rounds and did not substitute self-review.
- A separate read-only visual reviewer inspected the actual desktop and mobile baseline screenshots, supplied individual category judgments, and avoided claiming interaction verification.

## Instruction correction

Both visual trials exposed ambiguity about Iconography in an intentionally text-only UI. The skill now retains the category with a not-applicable status and excludes it from numeric aggregation. A follow-up visual-review trial applied that correction without changing other scores.

The writing-for-agents pass also grouped instructions into ordered execution steps, added completion criteria, and separated implemented revisions from proposed patches and visually unverified work. Skill frontmatter validation and Git whitespace checks passed.

## Limits

The trials did not run a complete three-round or twenty-round process, exercise the optional five-provider council, test every operating system or host, or independently verify the rubric against Theo Browne's original video. Screenshot-only editing, cross-provider rate-limit recovery, and multi-reviewer aggregation remain untested end to end.
