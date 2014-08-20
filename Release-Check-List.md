1. Make changes in the repository that needs to be released.
2. Update release notes in `HangFire.nuspec` and commit changes.
3. Change version number in AppVeyor.
4. Change version number in `build\HangFire.versions.targets`, run `build UpdateVersion` and commit changes.
5. Build the project using `build-ci` and upload NuGet packages on build success.
6. Prepare GitHub release.
7. Close the milestone (unless pre-release).
8. Tweet it.
9. Congratulations!