# renovatebot-configs


Centralized configurations for renovatebot. 

Please point to a tagged release.

## CI on Renovate PRs

`base.json` adds `[skip ci]` to the body of every Renovate commit, so GitHub Actions `push` and `pull_request` workflows don't run on Renovate PRs until a maintainer starts them.

To run CI, push an empty commit to the PR branch: `git commit --allow-empty -m "ci: run checks"`. Renovate then stops updating the branch. To hand it back, tick "rebase/retry" in the PR description; Renovate drops your commit when it rebases, so push another one before approving.

Auto-merged Renovate PRs land on `main` with `[skip ci]`, so push-to-`main` workflows such as release-please skip them; the next normal merge picks the change up.
