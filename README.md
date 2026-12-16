# Organization defaults

This public repository provides default issue forms, a pull request template,
contribution guidelines, and a security policy for organization repositories,
including private ones. A repository's own corresponding files take
precedence; issue templates are overridden as a group.

The issue forms request addition to project `CoffeeMD-HQ/2`. The person creating
an issue needs write access to the project, and the project's workflows control
its automatic status changes. Forms do not assign an area label; add the
appropriate one during triage. Blank issues are disabled in the web chooser,
but the API and CLI can still create issues without a form or project. For CLI
creation, use `gh issue create --project "<project title>"` to add the issue.

These defaults are not copied into repositories, and workflows, labels, and
dependency update configuration are not inherited. Keep private information out
of this public repository.

See [GitHub's documentation on default community health files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file).
