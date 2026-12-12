# Terraform Module for GitHub Repositories

This module creates GitHub repositories in line with our preferred configuration.

The `Main` ruleset requires pull requests, resolved review threads, signed commits,
and linear history. A separate `Review requirements` ruleset requires one approval,
code-owner review, and approval of the latest push. Repository administrators are
exempt from the review requirements, so they can merge their own pull requests
without manually bypassing the review rules. Other protections in the `Main`
ruleset continue to apply, and admins can still use its configured bypass mode for
those protections.

The `vulnerability_alerts` input is managed with the dedicated
`github_repository_vulnerability_alerts` resource. This resource is omitted for
archived repositories, where GitHub does not support vulnerability alerts.
