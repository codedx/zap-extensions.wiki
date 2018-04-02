# Update Workflow

We're developing on a branch of the original zaproxy/zap-extensions repo, so we need to fit to to that model as we add features/make changes/etc.

## Updating our Fork

This should be done periodically; especially before beginning any development work. Some generic instructions can be found [here](https://help.github.com/articles/syncing-a-fork/), though these instructions are modified to take into account that our work is based off of the `alpha` branch and the idea that we probably only want to ever fast forward our fork (and keep any development work in a branch).

1. If you haven't done so previously, [add a remote for the upstream repository](https://help.github.com/articles/configuring-a-remote-for-a-fork/) - in this case, `zaproxy/zap-extensions`. These instructions assume you have named the remote `upstream`.
2. Open a terminal to the repository, make sure you've checked out the `alpha` branch.
3. `git fetch upstream` to fetch new commits/pointers from the base repository.
4. `git merge --ff-only upstream/alpha` to update our copy of the branch from theirs. The `--ff-only` flag will prohibit actual merges from happening. We shouldn't be modifying this branch directly, so if we ever get into a state where we can't fast forward, someone's done something wrong.
5. Push back to GitHub.

## Making Changes

Create a new branch from `alpha`. The way we "release" is by sending pull requests back to the ZAP folks. A brand new branch should be created for every pull request that we make. Make changes and commit on this new branch until satisfied.

There's no hard-and-fast rule at the moment, so just break apart into logical units for pull requests.

## Making the Pull Request

After the changes have been tested, reviewed internally, and are ready to go, we need to make a pull request to get the changes merged in.

If there are more than a couple of commits, those should probably be squashed down into one. This can most cleanly be done by creating a new branch off of `alpha` and doing a `git merge --squash` of the development branch into the new branch.

Create a pull request from your development branch (or the branch you squash merged into, if you did that) to their alpha branch. Eventually, once we meet the requirements to move up from being an alpha plugin, this base branch will change. Give a concise description of what's been done in the pull request. They will review and comment/request changes/etc., so follow through on those as appopriate as you would do with internal reviews.

An example pull request can be found [here](https://github.com/zaproxy/zap-extensions/pull/584).

## After the PR

After the pull request is approved, delete any development/squash-merge branches that were created from our end. They're not needed anymore, and they'll just become out of date.