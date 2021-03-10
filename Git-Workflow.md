Having a sufficiently defined workflow is critical for maintaining a coherent repository structure. Git and GitHub provide a flexible set of tools, but don't provide explicit guidance when it comes to an overall development procedure. This project utilizes a simplified version of the common [Gitflow workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) to fill that gap.

# Issues

A typical code change starts with the creation of an GitHub Issue (sometimes called a "ticket" or "Feature" in other workflows). An Issue usually describes a specific, atomic software request that can be completed by a single developer. When an issue is created, it should be given a short description, including any relevant information that is needed to complete the task.

Issues should be created freely by all developers and testers and culled/prioritized regularly by the project manager or at group meetings. When an Issue is ready to be implemented, it is "assigned" to a specific developer.

## Issue Branches

When a developer begins work on an Issue, they should create a new branch off `develop` for their implementation. GitHub provides a unique numeric identifier to each Issue, but does not automatically link Issues and their corresponding branches, so the branch name itself should reflect this relationship. For example, an Issue with numerical identifier `#99` and title "Important New Feature Request" should have a corresponding branch name `issue-99-new-feature.xyz`, where XYZ are the developer's initials.

# Pull Requests

Once work on the Issue is completed and [verified](Coding-Checklist), a Pull Request is created to merge Issue branch back into `develop`. Because several issues may be in progress simultaneously, it's often necessary to first `rebase` the code on `develop` before merging. This command rolls back all the commits on the Issue branch, "fast forwards" any new commits on `develop` since the two diverged, and then reapplies the Issue's commits on top. For example, the `issue-99-new-feature.xyz` branch can be rebased as follows:

```bash
git fetch
git checkout issue-99-new-feature.xyz
git rebase origin/develop
*ATTENTION* If you do `git status` do not follow git's advice to `git pull`, do what's below instead
# Fix conflicts, if any
git push --force
```

The developer should add any relevant Reviewers to the Pull Request. Reviewers should verify the functionality of the implementation, and also use the [Coding Checklist](Coding-Checklist) to identify any other potential issues. **Nitpicking is encouraged at this stage of the process!** Once the Pull Request has been approved, the Issue can be merged into `develop` (using "Squash and Rebase"), and the Issue branch can be deleted.

# Releases

Once the code in `develop` is ready to be released, a Pull Request should be created to merge `develop` into `master`. Although all the new code in `develop` has by this point been reviewed separately, this last step serves as an opportunity for holistic testing before the new software is shipped. If any new problems are discovered at this point, corresponding Issues should be created to address them.

After the Pull Request is approved, `develop` is merged into `master` (using just "Rebase" this time, to preserve history), and a new Release can be created by clicking the "releases" link on the "Code" tab. The Release name and tag should be the semantic version of the code in the `master` branch, e.g. `v1.2.3`. 
