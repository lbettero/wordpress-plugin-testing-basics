---
name: wordpress-plugin-testing-basics
description: Plan, run and document WordPress plugin regression tests for shipped packages, hooks and user journeys.
---

# WordPress Plugin Testing Basics

1. Record the exact source revision or ZIP and actual WordPress, PHP, database and plugin dependency versions. Use a disposable site with synthetic content.
2. Choose cases for the affected behavior and prioritize the lowest supported environment and the environment affected by the change.
3. Use unit tests for isolated logic, WordPress integration tests for hooks and persistence, and browser tests for user-facing actions. Record expected outcomes and the user role for each case.
4. When distribution is in scope, install the exact ZIP and verify activation and the primary workflow. Test upgrade, deactivation and uninstall when behavior or data retention changes.
5. Record status per case and environment with commands or UI evidence. Rerun the failing case and relevant regressions after an authorized fix.

## Example

Install the build on a fresh site, publish a page with the plugin shortcode and view it as a visitor. Record activation, rendered controls and the result of the primary action.
