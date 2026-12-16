# Contributing

This is a shared starting point. Check the repository's README for its setup,
tests, and any project-specific guidance.

## Issues

- Search existing issues first. Use the task or bug form when appropriate:
  describe why the work matters and how to tell when it is done, or include
  the expected behavior and steps to reproduce a bug.
- Add an appropriate area label during triage. The shared forms request that
  the issue be added to the organization project, but the person filing it
  needs write access to that project. Its status depends on project settings.
- The API and CLI can bypass the forms. To add an issue to a project with the
  CLI, use `gh issue create --project "<project title>"`; check the issue's
  project and status afterward.
- Report security vulnerabilities privately, as described in the repository's
  security policy, rather than in an issue.

## Changes

For a repository you have cloned, start from its default branch and create a
branch for your change. This example uses `main` as the default branch:

```bash
git switch main
git pull --ff-only
git switch -c my-change
```

Make a focused change and run the relevant checks in the repository's README.
Review your changes, then stage the intended files, commit, and push:

```bash
git status
git diff
git add path/to/changed-file
git diff --cached
git commit -m "Describe the change"
git push -u origin my-change
```

Replace `path/to/changed-file` with the files you intend to include. Do not
commit secrets, and leave unnecessary personal or sensitive data out of
issues, logs, screenshots, and pull requests.

## Pull requests

Open a pull request against the repository's default branch and fill in its
template: explain what and why, how to verify it, and the related issue. When
the change completes an issue in the same repository, use `Closes #123` with
the appropriate issue number.

Check the results of required checks, respond constructively to feedback, and
follow the repository's review and merge rules.
