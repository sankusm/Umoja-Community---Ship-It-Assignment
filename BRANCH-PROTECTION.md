# GitHub Branch Protection Setup

1. Open the repository on GitHub.
2. Go to **Settings → Branches** or **Settings → Rules → Rulesets**.
3. Add a rule targeting `main`.
4. Enable **Require a pull request before merging**.
5. Enable **Require status checks to pass before merging** and select the CI job/check shown after the first successful workflow run.
6. Enable **Block force pushes** and **Restrict deletions**.
7. If required by the team, require at least one approval and dismiss stale approvals after new commits.
8. Save the rule and test it by opening a pull request.

The exact GitHub labels can differ between classic branch protection and repository rulesets.
