# Release OpenCode Controls

Use `v0.0.1-alpha.1` for the first opt-in release. Increase the alpha number for
subsequent trials. Use `v0.0.1` when the provider is ready for general selection.

Maintain the latest release. Ship verified fixes and improvements from `main` as soon as they are ready. We do not routinely backport fixes to older versions.

Prioritize security and usability over backward compatibility. Explain the benefit of each breaking change and give the user’s AI agent enough detail to prepare the migration and identify steps that require approval.

Keep existing settings, issued values and resource identities intact. Prefer automatic state upgrades. Before shipping a breaking change, test the migration with representative configuration and state. In the release notes, give users and agents the affected versions and resources, prerequisites, backup steps, relevant HCL before and after, any state moves, the expected plan and recovery steps. Stop before applying on any unexpected change. Flag state upgrades that prevent downgrades.

1. Run `mise run check`. Verify creation, refresh, import, and revocation with a
   fixture account. Record any tests run against OpenCode Console in the notes.
2. Add `release-notes/<tag>.md` with upgrade guidance and the verified scope.
3. Merge the reviewed changes. After Check passes on main, push an annotated
   tag on that commit.
4. The Release workflow builds and signs four packages, uploads them to a draft,
   checks the remote digests, and publishes the immutable release.
5. On first publication, select the repository in the Terraform Cloud GitHub App
   and publish it in the public `elephant-evergreen` namespace. Verify the exact
   version installs from Terraform Registry in an empty directory.

The release uses the repository's `GPG_PRIVATE_KEY` Actions secret. The public
key in `keys/release.asc` must be registered in the Terraform Registry namespace.
Use a new tag to correct a published release.

[Terraform Registry publishing](https://developer.hashicorp.com/terraform/registry/providers/publishing)
