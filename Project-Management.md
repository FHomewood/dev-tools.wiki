# Release Process
While the release process here is rather simple, it's important to have this information available all in one location so that future iterations can be released in future in a consistent manor. This is not to say that the release process will never change, quite the opposite. We hope to have this document and the process itself to mature with the project and to manage the complexity of the release process.

1. Create a release branch off of `main` named `release/x.y.z` where x, y, and z here are the major, minor and patch of the release.
2. Merge `develop` into your release branch.
3. Ensure the change-log is up to date according to the features to be released.
4. Update the python project TOML file to contain the correct semantic version.
5. Update the read-me file to contain the correct semantic version, including in the tag hyperlink.
6. Name the release in the read-me file, use a {{ adjective }} {{ noun }} structure where the adjective is related to the noun in some way.
7. Create a pull request to merge `release/x.y.z`⇒`main`. Use [this PR](https://github.com/FHomewood/dev-tools/pull/42) for reference.
8. Create a pull request to merge `release/x.y.z`⇒`develop`. Use [this PR](https://github.com/FHomewood/dev-tools/pull/43) for reference.
9. Create a new release, assigning a tag to the most recent commit to main. Include the change-log notes and a release statement of a paragraph or so.
10. Update the release assets to include any additional file download requirements (i.e. the meeting-notes.ps1 file).