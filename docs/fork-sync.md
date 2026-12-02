# Syncing official management-center

This fork keeps a rebase queue shape: `main` is an upstream release tag plus
one commit per fork change, with no merge commits of our own. Two GitHub
rulesets target the default branch. `general-practices` has a pull-request rule
(it refuses a direct push; the queue never lands through a pull request, see
"Verify, then land" below), a linear-history rule (it refuses a merge commit)
and a required `pullfrog-approval` check. `strict-pullfrog-approval` requires
`pullfrog-approval`. Neither ruleset has a force-push rule, so the landing push
below needs both temporarily disabled. Note the upstream tag itself may contain
merge commits from upstream's own dev branch (e.g. `aba373a` inside v1.23.1). A sync
also pushes the upstream commits between the old tag and the new one, so merges in
that range are refused by linear history (for v1.27.4: `28182ef9`, `18906172`,
`36083b08`; for v1.28.0: `d0126752`, `2da3e263`, `b616482b`, `9494c5e9`,
`4a605466`, `1e22a7fd`; for v1.29.0: `74c99423`), and the landing push needs the rulesets disabled. Merges below the
new tag are inherited as-is; the verify step counts only merges above it.

Track **stable release tags** (`v*`). `upstream/main` may move past the latest
tag with unfinished work; never base fork work on an untagged tip.

Every behaviour the fork changes inside an official file has a section in
[fork-decisions.md](fork-decisions.md) holding its policy and the command that
proves it. The commits carry the code; that file carries the why.

## Pick the target

```bash
git fetch upstream --tags
git tag --list 'v*' --sort=-v:refname | head -5
```

Take the newest tag that is an ancestor of `upstream/main` and newer than your
base. Upstream releases are linear — each contains the previous. The listing
sorts by version, not ancestry, so confirm before basing work on it:

```bash
git merge-base --is-ancestor <tag> upstream/main && echo ANCESTOR || echo NOT-ANCESTOR
```

## Rebase

```bash
git status --porcelain                                   # must be empty
git branch backup/pre-sync-$(git rev-parse --short HEAD)
git push origin backup/pre-sync-$(git rev-parse --short HEAD)
```

Push the backup. A branch that exists only on your machine is not a backup.
Delete it after the queue lands so stale backups do not pile up:

```bash
git push origin --delete backup/pre-sync-<sha>
```

Then, for each fork commit from oldest to newest, cherry-pick (or rebase)
it onto the new tag, resolving conflicts as unions per the queue notes in
the task history. Never merge upstream `main` into the fork, and never
create a merge commit of your own.

## Verify, then land (force-with-lease push)

```bash
bash scripts/fork-verify.sh
bun run verify
```

Both must be green before landing. Landing is a force-with-lease push of
the rebased queue — `git push --force-with-lease origin HEAD:main` — which
the ruleset normally rejects, so:

1. Confirm `origin/main` has not moved since the replay base (if it has,
   re-evaluate — do not blindly overwrite).
2. As a repo admin, temporarily set active rulesets (`general-practices`
   and `strict-pullfrog-approval`) enforcement to `disabled` via the API,
   push immediately, then set them back to `active` and verify. Keep the
   window to minutes (PUT of full object with enforcement modified; partial
   `-f` flags do not override `--input`):
   ```bash
   for id in $(gh api repos/{owner}/{repo}/rulesets --jq '.[] | select(.enforcement == "active") | .id'); do
     gh api repos/{owner}/{repo}/rulesets/$id --method PUT --input - \
       <<< "$(gh api repos/{owner}/{repo}/rulesets/$id | python3 -c "
   import json,sys; d=json.load(sys.stdin); d['enforcement']='disabled'; print(json.dumps(d))")"
   done
   git push --force-with-lease origin HEAD:main
   for id in $(gh api repos/{owner}/{repo}/rulesets --jq '.[] | select(.enforcement == "disabled") | .id'); do
     gh api repos/{owner}/{repo}/rulesets/$id --method PUT --input - \
       <<< "$(gh api repos/{owner}/{repo}/rulesets/$id | python3 -c "
   import json,sys; d=json.load(sys.stdin); d['enforcement']='active'; print(json.dumps(d))")"
   done
   ```
   (Legacy branch protection is not enabled on the fork — the branches API
   returns 404 — so the ruleset above is the only enforcement; there is no
   PR-landing path, force-with-lease is the landing method.)
3. Verify the landed `main`: `git rev-list --merges --count
   <tag>..origin/main` must show no merge commits beyond any the upstream
   tag itself already contained.

## Releases from the queue

Tag the queue tip on `main` (never a feature branch), then push the tag:

```bash
git tag vA.B.9NN && git push origin vA.B.9NN
```

`A.B` tracks the upstream tag the queue sits on; patch `9NN` (the 900
series, e.g. `v1.23.905` on upstream `v1.23.1`) marks fork revisions.
Upstream owns the low patch range, so never mint below `900` on a shared
`A.B` line — if upstream's own patches ever approach `900`, roll the fork
line forward to the next minor first. The `v*` tag build publishes
`management.html` to the fork's GitHub Release; the proxy picks it up via
`panel-github-repository`. Version bumps live in the tag — never land
version churn as a separate queue commit.

## What not to do

- Merge upstream `main` into the fork, or merge with a merge commit.
- Treat "the symbol still exists" as preserved. After a sync, run the verify
  script — do not eyeball it.
- Take `theirs` wholesale to make a conflict go away. Re-read the decision
  section and preserve the policy, not the line numbers.
