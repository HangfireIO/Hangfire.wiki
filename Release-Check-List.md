1. Make changes in the repository that needs to be released.
2. Update release notes in `HangFire.nuspec` and commit changes.
3. Change version number in `build\HangFire.versions.targets`, run `build UpdateVersion` and commit changes.
4. Build the project using `build` and upload NuGet packages on build success.
5. Prepare GitHub release.
6. Tweet it.
7. Congratulations!