# Reviewer credential isolation

## Security boundary

- Candidate PR content is untrusted and is never executed by the audit workflow.
- Candidate checkout and filename/YAML inspection run in a separate read-only job without `POLIEDBC_PAT`.
- The audit uses only Git metadata and Ruby's safe YAML loader. It does not invoke repository scripts, build steps, package hooks, or candidate workflows.
- The credential-bearing comment job runs on a separate GitHub-hosted runner and checks out only the trusted `main` branch helper.
- The workflow can run only when dispatched from `refs/heads/main`.
- The PAT is used only by the trusted helper to post an audit comment. Automated comments are not approvals and do not replace independent human review.
- The scheduled hygiene workflow is read-only and no longer requires PAT/GPG secrets or write permissions.

## Known limitations

The filename and YAML checks are a narrow automated inspection, not a complete security audit. Run the repository's required CI, dependency, CodeQL, secret scanning, signed provenance, and independent review gates on the exact candidate SHA.

## Rollback

If the workflow fails, disable it through approved repository administration. Do not restore a workflow that executes PR-controlled code in the same job or runner that receives reviewer credentials.
