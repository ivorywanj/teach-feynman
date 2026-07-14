# Release Checklist

Do not publish a release until every item is complete.

- [x] Create the real public repository.
- [x] Add the verified repository URL to the plugin manifest.
- [x] Add a remote installation command to `README.md` using the real repository name.
- [ ] Create the release tag that the installation command references.
- [ ] Install the plugin from that remote repository in a fresh Codex configuration.
- [ ] Verify the exposed names are `teach-feynman:teach` and `teach-feynman:fm`.
- [ ] Run all eleven evaluation cases in fresh tasks.
- [ ] Run the privacy, secret, symlink, JSON, and relative-link checks.
- [ ] Confirm both the repository and installed plugin cache contain `LICENSE` and `NOTICE.md`.
- [ ] Confirm the upstream attribution and baseline commit are unchanged.
- [ ] Update `CHANGELOG.md` and remove any unreleased wording.
