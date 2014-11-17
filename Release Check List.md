1. Make changes in the repository that needs to be released.
2. Update documentation (at least for production-ready versions)!
3. Update release notes in `Hangfire.nuspec` and commit changes.
4. Change version number in AppVeyor.
5. Change version number in `build\Hangfire.versions.targets`, run `build UpdateVersion` and commit changes.
6. Build the project using `build-packages` and upload NuGet packages on build success.
7. **Check it!**
7. Prepare GitHub release.
8. Close the milestone (unless pre-release).
9. Tweet it.
10. Congratulations!

**Before making production release, build prerelease package versions first and make sure they working fine with every other dependent package.**