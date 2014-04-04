* [ ] Make changes in the repository that needs to be released.
* [ ] Update release notes in `HangFire.nuspec`.
* [ ] Change version number in `build\HangFire.versions.targets`, run `build UpdateVersion` and commit changes.
* [ ] Build the project using `build` and upload NuGet packages on build success.
* [ ] Prepare GitHub release.