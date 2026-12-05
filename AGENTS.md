# AGENTS.md — git_cgallagher.orchestration

Ansible collection (public repo) holding strategy plugins. Read `~/Code/AGENTS.md` first for workspace-wide
rules.

## Layout
- `plugins/strategy/time_offset.py` — the only plugin. `OffsetScheduler` (pure, unit-tested) hands out start
  slots per queue key. The key is `('task', task._uuid)` by default or `('key', <time_offset_key>)`; the tags
  keep a user key from colliding with a uuid. `StrategyModule` subclasses ansible-core's `free` strategy.
- `docs/examples.md`: the usage guide. Every YAML block must parse. Every play must pass `ansible-playbook
  --syntax-check` with the collections it uses installed, and every module option must exist per
  `ansible-doc -j`. This was checked by script when the guide was written (2026-10-28; not in CI, since it
  needs those collections). Re-check any example you change, and keep its `-vv` output text matching the
  plugin's `display.vv` messages.
- `tests/unit/` — scheduler tests with a fake clock.
- `tests/integration/targets/time_offset/` — `runme.sh` drives playbooks against six `connection: local`
  hosts; `probe.py` logs real start times and `check_starts.py` asserts on them.
- `extensions/molecule/default/`: the Molecule scenario. Four `python:3.13-slim` containers, created by the
  shared `molecule-git-cgallagher` driver (git-cgallagher/ansible-collection-molecule) and reached over the
  `community.docker.docker` connection; `prepare.yml` copies the integration target's `probe.py` onto each
  host, and `verify.yml` merges the hosts' start logs and runs the same `check_starts.py`. Tool versions come
  from the ansible-runtime image (`RUNTIME_IMAGE`); `collections.yml` declares the range it needs.
  `extensions` is in `galaxy.yml` `build_ignore`.
- `meta/runtime.yml` `requires_ansible` and the CI matrix in `.github/workflows/ansible-test.yml` must
  cover the same versions.

## How the plugin hooks into core (read before changing it)
- It does **not** copy `free.run()`. It overrides `_queue_task` (to hold a task until its start slot) and
  `_process_pending_results` (which `free` calls on every pass, to release held tasks). Those two
  signatures have stayed the same from 2.18 through devel (checked by hand, 2026-10). The minimum is 2.19 (2.18 was dropped near its EOL).
- A held host **must** be marked in `_blocked_hosts`. `free` has already advanced the host past the task
  and would otherwise hand it the next one. On ≤2.21, `free` sets the flag before `_queue_task`; on devel
  (ansible/ansible commit `0e69d86c0`, 2026-07-01), base `_queue_task` sets it. The plugin sets it
  itself, so it works either way.
- `throttle` is enforced again at release: `free` checks it before `_queue_task` but counts only running workers,
  so held tasks all slipped past it (fixed 2026-10-28, integration case 11). `_can_start` checks throttle *and*
  `OffsetScheduler.gap_elapsed` against the real last start, because a task throttle held past its slot no longer
  matches the reservations.
- Skipped tasks take no slot: `_when_is_false` calls `Task._resolve_conditional(task.when, task_vars)`, the
  same check `TaskExecutor` makes (same signature in 2.19, 2.21 and devel). It may only ever answer "skip"
  when that's certain. Any exception, and any looped task, means "hold". A wrong "skip" for a task that then
  runs would start it outside its slot; a wrong "hold" only costs time. Integration case 10 pins it.
  It also holds (without evaluating) when a `when` string calls `lookup`/`query`/`q` (`_LOOKUP_CALL`) or when
  `time_offset_check_when` is false, so lookups don't run twice. Case 12 counts lookup runs (6 = once, 12 =
  twice). ansible-core 2.19 deprecated `disable_lookups`, so a static check is the only reliable option.
- The `OffsetScheduler` is a **class attribute** on purpose: Ansible builds a new strategy object for every
  `serial` batch, and per-instance state reset the gap at each batch boundary (caught in review 2026-10-27,
  pinned by integration case 7). Task `_uuid`s are stable across batches.
- Never `sleep` in these hooks. One loop drives every host.
- Templating uses `TemplateEngine`, the engine `free` itself uses since 2.19. It's a private import, so check it whenever a new ansible-core release is added to the matrix.

## Testing
`ansible-test` needs the checkout at `ansible_collections/git_cgallagher/orchestration/`. Run
`ansible-test {sanity,units,integration} --docker default` from there. macOS has no `timeout` binary, so
`runme.sh` only runs as-is inside the test container. The integration run takes about a minute.
CI runs on every PR, on every push to `main`, and **monthly on a schedule** (`17 13 1 * *`). The schedule
exists because the plugin hooks ansible-core internals, so an upstream release can break it with no change
here. A failed scheduled run emails the owner. ansible-core `devel` is **not** tested (owner decision,
2026-11-01; the `devel-venv` canary jobs were removed): CI covers released `stable-*` branches only, so
an upstream change shows up when its release is added to the matrix. ⚠️ GitHub disables scheduled workflows in a public repo after **60 days with no
commits**, so the monthly run stops silently if the repo goes quiet. Re-enable it under Actions →
ansible-test.
⚠️ Gotcha (if devel testing ever comes back): devel's test container failed to start on GitHub's
`ubuntu-latest` runners (`ansible-test` exits while remounting `/sys/fs/cgroup`, 2026-10-27/28), so the old
canary ran `ansible-test --venv --requirements` with no container. Released versions run fine in the container.
⚠️ Gotcha: `probe.py` timestamps a task when its Python process starts on the host, not when Ansible launches
it (the moment the plugin actually spaces). On a busy runner that adds up to ~0.4s of variation, which once
failed a 0.85s floor with a 0.776s gap, 2026-10-27. All 1s-gap checks now share `MIN_GAP=0.7` in
`runme.sh`. If CI flakes, widen the tolerance; don't drop the assertion.

### Molecule
`molecule test` from the repo root (Docker running). Exactly as CI runs it, in the ansible-runtime image
(pinned ansible-core, Molecule, the driver and community.docker; tag + digest in `ansible-test.yml`'s
`RUNTIME_IMAGE`):

```bash
export RUNTIME_IMAGE=$(sed -n 's/^ *RUNTIME_IMAGE: //p' .github/workflows/ansible-test.yml)
.github/ci/runtime.sh molecule test
```

Or with your own tools:

```bash
export RUNTIME_IMAGE=$(sed -n 's/^ *RUNTIME_IMAGE: //p' .github/workflows/ansible-test.yml)
docker run --rm "$RUNTIME_IMAGE" cat /usr/share/ansible-runtime/constraints.txt > /tmp/constraints.txt
pip install -c /tmp/constraints.txt ansible-core molecule \
  "molecule-git-cgallagher @ git+https://github.com/git-cgallagher/ansible-collection-molecule@v0.2.0"
```

About a minute. It runs in the `molecule` CI job on the newest stable core. It is a second harness over the same plugin: what
it adds over `tests/integration` is real remote hosts and connection overhead, plus testing the built collection.
Keep plugin behavior cases in `runme.sh`; add a Molecule check only for something a remote connection could change.
Timings measured 2026-10-31 on Docker Desktop: every gap within 1.90–2.07s of the 2s setting; the verify window is
1.4–2.6s. The `control` task (task-level `time_offset_seconds: 0`, run first, before spacing spreads the hosts) must
collide (`--expect-collision 0.5`; measured spans ≤13ms), so a broken log merge or checker can't pass silently. Both
directions were checked 2026-10-31: `-e time_offset_seconds=0` fails the spaced checks, and `-e time_offset_seconds=2`
(extra vars beat task vars, so the control gets spaced) fails the control.
- ⚠️ Molecule (ansible-compat) **builds the checkout and installs it into `~/.ansible/collections`**, overwriting any
  `git_cgallagher.orchestration` there, Galaxy installs included. That is how the scenario finds the collection
  without an `ansible_collections/` path, and why `extensions` must stay in `build_ignore`.
- ⚠️ Molecule 26 reads collection requirements from `collections.yml`, not `requirements.yml`. The "Missing roles
  requirements file" and "Missing playbook" (cleanup) warnings are expected and harmless.
- ⚠️ `molecule --version` (and every command) shells out to `ansible-config`, so the venv's `bin/` must be on `PATH`
  or it crashes with `FileNotFoundError: 'ansible-config'`.
- There is no idempotence step: each converge appends to the probe logs, and `prepare.yml` clears them.
- The scenario's platforms are names only: the driver's docker kind takes the image from
  `driver.options.platform_defaults` and runs `sleep infinity`, and fails on any platform key it doesn't know
  (molecule-plugins' key names; list in the driver's README).
- CI's `molecule` job runs in the ansible-runtime image (since 2026-11-01), through `.github/ci/runtime.sh`
  (`docker run` with the checkout at the same path, the runner's network and Docker socket), and installs
  nothing. Bump `RUNTIME_IMAGE`'s tag and digest together, to an ansible-runtime release. The image is root, so
  "`~/.ansible/collections`" above is `/root/.ansible/collections` inside a throwaway container: nothing
  persists. Every tool version comes from `RUNTIME_IMAGE` (ansible-runtime's shared dependency model,
  ansible-runtime#8): `galaxy-publish.yml` and local installs read the image's
  `/usr/share/ansible-runtime/constraints.txt`. No file here pins a version
  (`extensions/molecule/requirements.txt` was removed 2026-11-01).

## Releasing
**Galaxy follows `main` automatically, after CI** (`.github/workflows/galaxy-publish.yml`). When a merge's
`ansible-test` push run on `main` passes, and on a manual run, the release gate (below) first proves the commit
passed CI on `main`. The publish job then checks out that commit and asks Galaxy whether its `galaxy.yml` version
exists. If it doesn't, the workflow builds, publishes (and waits for Galaxy's import), then tags `v<version>` on that
commit and creates a GitHub release with the tarball. Galaxy versions are immutable, so **to release, bump
`version` in `galaxy.yml` and add a `CHANGELOG.md` entry in the same PR**. Merges that don't bump it publish
nothing. No check enforces a bump (there is no version-bump job here): publishing happens only when `galaxy.yml`
holds a version Galaxy lacks (0.2.2 is the latest on Galaxy, 2026-12-04), so a shipped change merged without one,
`README.md` and `CHANGELOG.md` included (both ship in the tarball), reaches Galaxy with the next bump. Before the
release gate (2026-12-04), the workflow ran on every push to `main` and published without waiting for CI.
- **Merge one PR at a time and let its `galaxy-publish` run finish.** A version bump now reaches Galaxy after the
  merge's CI, minutes after the merge instead of seconds. In ansible-collection-isc, a PR merged in that window
  left `GITHUB_TOKEN` unable to tag the older commit (its workflows differed from `main`'s): `gh release create`
  failed with HTTP 403 "Resource not accessible by integration" (isc 1.3.1, 2026-10-28). Here
  the tag step runs only in the run that published, so a re-run finds the version on Galaxy and skips publishing
  and tagging alike: the tag and GitHub release then have to be made by hand.
- The token is the `GALAXY_API_KEY` secret in the **`galaxy` environment**, which only `main` can deploy to.
  It isn't a repo secret, so PR workflows can never read it. Until it's set, the workflow skips publishing with a
  warning and stays green. After adding it, re-run the workflow (Actions → galaxy-publish → Run workflow).
- `ansible-core` is pinned in that workflow, and Dependabot doesn't update pip pins inside workflow steps, so bump
  it by hand when the CI matrix moves on.
- Namespace is `git_cgallagher` on purpose. Galaxy creates a namespace automatically from the GitHub username
  at first login, turning hyphens into underscores, so `git-cgallagher` becomes `git_cgallagher` with no
  request needed. `cgallagher` and `appalachiancloud` were both considered and were free on Galaxy
  (2026-10-27), but either needs a request on the Ansible forum. Changing the namespace later renames the
  collection's full name and breaks existing `strategy:` lines, so treat it as a major version.
- One-time setup by the owner: log in to galaxy.ansible.com with GitHub (this creates `git_cgallagher`), create
  an API token, then run `gh secret set GALAXY_API_KEY --env galaxy --repo git-cgallagher/ansible-collection-orchestration`.
  It prompts for the value, so the token never reaches shell history or chat.

### The release gate
**Only a commit that passed CI on `main` is published** (2026-12-04, the gate `git_cgallagher.aws` piloted). Every
`galaxy-publish.yml` run starts with the `gate` job, which runs `.github/ci/ci-green.sh` before the publish job
checks anything out:
1. It fixes one commit: the CI run's `head_sha` after `ansible-test`, or `main`'s head, resolved once, for a manual
   run. A manual run takes no SHA, so no caller picks the commit.
2. It requires that commit on `main` (`compare/<sha>...main` is `identical` or `ahead`).
3. Every check `main`'s rulesets require (all 10 are `ansible-test` jobs) must be a job in that commit's **push**
   run on `main` in this repository. Each such job must be success, or skipped, and the run must have concluded
   success.

Any error, missing run or red run fails the job with the reason as an `::error::`, and nothing is published. The
`publish` job then checks out, publishes and tags exactly the commit the gate printed, and checks the checkout
against it. The gate job has no environment or secret. Its token is `contents: read` plus `actions: read` (to list
the runs); the publish job keeps `contents: write` and the `galaxy` environment. The gate script comes from the
same commit as the running workflow file (`github.sha`), never from the CI run's `head_sha` once `main` has moved
on. After a merge, and on every manual run from `main`, that is `main`'s head, which is also the commit the gate
judges. `ansible-test`'s monthly and manual runs on `main` start `galaxy-publish` too: the gate's `if:` skips
those runs and any red run, and the publish job with them. There is no weekly publish run here (aws has one), so a
publish run that fails or is cancelled stays undone until the next merge or a manual run from `main`.

Both scripts are copied byte for byte from `git-cgallagher/ansible-collection-aws`, so their comments name aws's
`release.yml` and `lint` job: here they are `galaxy-publish.yml` and the `release gate tests` job in
`ansible-test.yml`. Change them in aws first, copy them back, and compare `git hash-object` with aws's blobs.
`.github/ci/ci-green-test.sh` tests the gate offline, including the exact command line the gate step passes on
each trigger (`step_args` in the suite, `--wait 1200` included), so if this repo's gate step ever passes other
flags, the suite no longer tests it.

```bash
# offline tests, with a fake gh (needs jq); CI's `release gate tests` job runs them
.github/ci/ci-green-test.sh
# live and read-only, with your gh login: prints the commit a manual run would publish, or fails with the reason
.github/ci/ci-green.sh --repo git-cgallagher/ansible-collection-orchestration --ref refs/heads/main \
  --event workflow_dispatch
# what the run after CI does for a given commit
.github/ci/ci-green.sh --repo git-cgallagher/ansible-collection-orchestration --ref refs/heads/main \
  --event workflow_run --sha <40-character sha> --run-event push --run-head-branch main \
  --run-head-repo git-cgallagher/ansible-collection-orchestration --run-conclusion success
```

- ⚠️ **The release gate counts only push runs on `main`.** A pull request's CI doesn't count. A PR head that came
  in by merge commit is on `main`, but its only runs are pull_request runs, so the gate refuses it; the merge
  commit's own push run is what counts. A manual run publishes `main`'s head only, and a manual run started on any
  other branch fails at the gate. When a manual run finds `main`'s CI still running, the gate waits up to 20
  minutes, then fails; the publish run after that CI run publishes it.
- ⚠️ **A new required check must run on push to `main`**, or every publish run fails at the gate with "is not a
  job in any push run". So no PR-only workflow and no `paths:` filter for a workflow that holds a required check.
  A job that is skipped on push is fine. The gate reads today's rules, so add a check to the ruleset only once
  `main`'s latest push run has that job; until the next merge, manual runs fail otherwise.
- ⚠️ **`main`'s push run is deleted after 90 days.** Since 2026-10-01 GitHub's Actions retention covers workflow
  runs and checks too, and 90 days is the most a public repository can keep (this one is set to 90). So about 90
  days after the last merge, a manual run's gate fails with "no push run on main" until something merges. Nothing
  is published, which is correct. With no scheduled publish run, nothing turns red on its own; any merge to `main`
  gives the gate a fresh run.
- ⚠️ **A required check whose job was skipped on the push run counts as passing.** That is GitHub's own rule for
  required checks: a job skipped by its `if:` reports success. No required job here is skipped on push today. A
  merged change that skips required jobs on push passes the gate too. Like any merged change that weakens CI,
  catching it is code review's job, not the gate's.
- ⚠️ **While the gate waits, a third trigger cancels the pending run.** A `galaxy-publish` run holds the
  `galaxy-publish` concurrency group from start to finish, and the gate's wait (up to 20 minutes, `--wait 1200`,
  when a manual run finds `main`'s CI running) makes that window longer. GitHub keeps one pending run per group
  (the default `queue: single`), so a third trigger in that window cancels the pending run and takes its place.
  `ansible-test`'s monthly and manual runs on `main` start `galaxy-publish` runs too, which skip the gate, so the
  run that takes the place may publish nothing. Nothing wrong is published; the next merge's run or a manual run
  from `main` publishes `main`'s head.

## Repo security (public repo)
- `main` is protected by the ruleset **"main protection"**: changes go through a PR, force-push and deletion are
  blocked, there's no bypass, and 10 checks are required: the 9 `stable-*` checks
  (`sanity|units|integration (stable-2.19|2.20|2.21)`) and `molecule` (added 2026-10-31, after it passed on PR 12). When the supported versions change,
  update the matrix, `meta/runtime.yml` **and** the ruleset's required checks together, or PRs block on
  checks that no longer run.
- Actions are pinned to commit SHAs with a version comment; `.github/dependabot.yml` bumps them monthly.
  Never replace a pin with a tag.
- Every CI job sets `timeout-minutes` (2026-11-01): GitHub's default is 6 hours, and a stalled install would
  hold the runner that long. 15 minutes for each job (30 for `molecule`, whose step keeps its own 15), several
  times their slowest green run. A new job needs one too. `release gate tests` (2026-12-04) has 10, the floor:
  it runs an offline suite for under a minute. `galaxy-publish.yml`'s `gate` job has 30: it takes seconds, but a
  manual run may wait up to 20 minutes for `main`'s CI (Releasing, The release gate).
- Secret scanning, push protection, Dependabot alerts and security updates, and private vulnerability
  reporting are on (`SECURITY.md`).
- **CodeQL** default setup is on (since 2026-10-28) for **`python` and `actions`**, with the default query suite.
  Python was enabled by hand. GitHub added `actions` itself once the repo had workflows, so the workflow files
  are scanned for security mistakes too. It runs on every PR, on pushes to `main` and weekly. Its checks
  (`Analyze (python)`, `Analyze (actions)`) are not required by the ruleset.
- **Repo auto-merge is off** (`allow_auto_merge: false`, turned off 2026-10-28). It was switched on briefly
  to auto-merge PR 1, then turned off by owner decision: merges are done by hand once every check is
  green. Auto-merge would only wait for the 10 required checks.
- The workflow is `permissions: contents: read`, has no secrets and uses `pull_request`, not
  `pull_request_target`. Keep it that way.

## Conventions
- License is GPL-3.0-or-later, and must stay so: the plugin subclasses GPL code from ansible-core.
- Branch + PR; `main` is protected by convention.
- **Only a commit that passed CI on `main` is published** (release gate, 2026-12-04): `galaxy-publish.yml` runs
  after `ansible-test` on `main`, and its `gate` job checks the commit before the publish job checks anything out
  (Releasing, The release gate). Keep every workflow that holds a required check running on push to `main`.
