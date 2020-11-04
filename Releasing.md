# Make a new Release

This job is a sweet end after hard work of fixing bugs and adding new features abut till very crucial because when a package is released to `pip` cannot be changed...

**Note** that `pip` takes the package and sign with the release version, this version is unique and unlike GitHub release, once it is released it does not allow to (after removing the original one) use its release number anymore in the future...

## Release strategy

We are utilizing [semantics version convention](https://semver.org/) structured as M.F.B meaning Major, Feature, and Bugfix release.
We keep all development in the default branch, so all PRs are targeting the `master` branch and all Major and Feature releases are tagged on this default branch. The Bugfix releasing is tightly linked to its closes Feature release (note that M.0.0 is also Feature release even F=0), in particular with each feature release M.F.0 we create a branch with the then very same name `release/M.F.x` where _M_ and _F_ are specific numbers and _x_ stands for the floating bugfix branch. This yield to cherry-picking bugfix commits from the default branch to this bugfix branch, see illustration below:
```
master:  ---f1----f2----f3---b1---b2---f4---b3---f5---b4---b5---b6---f6---b7---f7---f8---b8---b9---
                        |                                                           |
TAG:                   1.0.0              1.0.1                1.0.2               1.1.0    1.1.1
                         \                  |                    |                   \        |
release/1.0.x:            \--b1---b2--------b3---------b4---b5---b6                   |       |
release/1.1.x:                                                                        \--b8---b9
```

## Release process

1. check that all tests are passing and all badges are fine - green
2. double check the docs (even we have docs build among check it is better to check `latest` [build](https://pytorch-lightning.readthedocs.io/en/latest/))
3. set the release version in `__init__`
4. check that you have included all substantial changes in [CHANGELOG.md](https://github.com/PyTorchLightning/pytorch-lightning/blob/master/CHANGELOG.md) together with release number and date (and remove redundant blank lines in list)
5. _[optional]_ create `sdist` locally and check if the attached package decoration (it is generated from our Readme) is correct and all images are shown
6. Finally, [create the release](https://github.com/PyTorchLightning/pytorch-lightning/releases/new) which is automatically pushed to `pip`
7. Open [Read-The-Docs](https://readthedocs.org/projects/pytorch-lightning/) and build release docs for this new release

### Release notes

The release notes shall be composed of the following three sections:
- The key changes, some short description of highlights of this release
- Detail changes - we simply take the related section from CHANGELOG
- Contributors - parade all PR's authors who contributed to this release, you can use [this script](https://gist.github.com/Borda/b28407a02750815f183ecc3d7d02b0b3)

### After the release

- do any promo as needed...
- add me section to CHANGELOG and keep in mind that already created PRs are adding their changes to past release which shall be moved to the new unreleased section...