# Fork Repository Release Procedure

Run the **Release repository** workflow manually from `main`. It creates a
`vMAJOR.MINOR.PATCH` tag at the current `main` commit and publishes a GitHub
release with generated notes. By default it increments the patch version of the
highest published, non-prerelease `vMAJOR.MINOR.PATCH` release; layer releases
and drafts are ignored. Select a minor or major bump, or provide an exact version
(including the `v` prefix) to override the bump. The version must be greater
than the latest stable repository release, and the tag must not already exist.
An exact version is required if there is no prior stable repository release.

If tag creation succeeds but release creation fails, create the release for the
tag manually or remove the tag before retrying. This workflow does not publish
Lambda layers; those use the separate `layer-*` tags described in `RELEASE.md`.
