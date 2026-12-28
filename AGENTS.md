# Repository instructions

- Write public documentation, examples, diagnostics, and commit messages in English.
- Follow the [public information rules](CONTRIBUTING.md#public-information) for documentation, examples, issues, pull requests, commits, and release notes.
- Use Go and the Terraform Plugin Framework. Run `mise run check:finish` before publication.
- Keep ordinary tests offline with synthetic identities and fixture credentials.
- Keep credentials, state, saved plans, and machine-specific paths out of commits and logs.
- Preserve remote IDs and issued values during import. Do not claim that imported secret values can be recovered.
- Preserve license and attribution notices. Add code comments only on request.
- Explain the reason for each commit and include an AI co-author trailer when applicable.
