# Terraform Module for GitHub Repositories

This module creates GitHub repositories in line with our preferred configuration.

The `Main` ruleset requires pull requests, resolved review threads, signed commits,
and linear history. A separate `Review requirements` ruleset requires one approval,
code-owner review, and approval of the latest push. Repository administrators are
exempt from the review requirements, so they can merge their own pull requests
without manually bypassing the review rules. Other protections in the `Main`
ruleset continue to apply, and admins can still use its configured bypass mode for
those protections.

The `pages` and `vulnerability_alerts` inputs are managed with the dedicated
`github_repository_pages` and `github_repository_vulnerability_alerts` resources.
These resources are omitted for archived repositories.
