# Make a new Release

This job is a sweet end after hard work of fixing bugs and adding new features abut till very crucial because when a package is released to `pip` cannot be changed...

**Note** that `pip` takes the package and sign with the release version, this version is unique and unlike GitHub release once it is released it does not allow to (after removing the original one) use its release number anymore in future...

### Before the release

1. check that all tests are passing and all badges are fine
2. double check the docs (even we have docs build among check it is better to check `latest` build)
3. set the release version in `__init__`
4. create a tag with the same version (not Release yet)
5. check created docs for this tag on Read-The-Docs and add the link to README
6. add release number and date to last changes in CHANGELOG and remove redundant blank lines
7. create `sdist` locally and check if the attached package decoration (it is generated from our Readme) is correct and all images are shown
8. Finally, create the release which is automatically pushed to `pip`

### Release notes

The release notes shall be composed of the following three sections:
- The key changes, some short description of highlights of this release
- Detail changes - we simply take the related section from CHANGELOG
- Contributors - parade all PR's authors who contributed to this release, you can use [this script](https://gist.github.com/Borda/b28407a02750815f183ecc3d7d02b0b3)

### After the release

- do any promo as needed...
- add me section to CHANGELOG and keep in mind that already created PRs are adding their changes to past release which shall be moved to new unreleased section...