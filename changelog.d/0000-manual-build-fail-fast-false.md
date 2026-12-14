**chore(ci): manual-build legs run with `fail-fast: false`.**

GitHub's matrix default is `fail-fast: true`: one failing leg cancels every other in-progress and pending leg. A musl-only break therefore killed the macos/gnu/windows builds mid-flight and the run produced no artifacts at all, even though those legs were green.

With `fail-fast: false`, every leg runs to completion independently: surviving legs still produce and upload their artifacts, and the failed leg reports red on its own. The workflow still fails overall — nothing is masked, only the blast radius is contained.
