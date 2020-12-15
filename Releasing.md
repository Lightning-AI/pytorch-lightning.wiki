# Make a new Release

This job is a sweet end after a hard days' work of fixing bugs and adding new features, but still very crucial because when a package is released to `pip` it cannot be changed...

**Note** that `pip` takes the package and sign with the release version, this version is unique and unlike GitHub releases, once it is released it does not allow to (after removing the original one) use its release number anymore in the future...

## Release strategy

We are utilizing [semantics version convention](https://semver.org/) structured as M.F.B meaning Major, Feature, and Bugfix release.
We have separated the bug-fix and feature development (also internal refactoring) into two parallel streams to increase the PL stability.
Also for the elimination of any coincidences in parallel develop branches/PRs and for future simplification, we enforce linear history meaning that all PR before imaging has to be aligned to on top of the target branch and all tests have to pass accordingly.
Spoke about the linear history, all releases from now (as we did till v1.0.5) shall be made from the master/default branch (all the relevant tags shall be found on this branch).

_Note: The Bugfix releasing is tightly linked to its closes Feature release (note that M.0.0 is also Feature release even F=0), in particular with each feature release M.F.0 we create a branch with the then very same name `release/M.F.x` where _M_ and _F_ are specific numbers and _x_ stands for the floating bugfix branch._

Said so we strictly differ from bug-fix PRs and enhancement/refactoring PRs:
- **bug-fix**: they are critical and they shall land as-soon-as-possible and the master branch to be released with the sooner bug-fix release.
- **enhancement/refactoring**: there are essential for PL evolutions, but they are not critical or (most likely) fixing anything on the latest feature release...

### Extra notes for feature branch/release
1. there is an extra development branch `release/M.F-dev` and all these PR shall land there
2. this branch shall be kept updated against the master, at-this-moment we will merge master (better rebase master) after each bug-fix release is made, approximately every week
3. when the times come and the last bug-fix release is made for past feature release (as we run 8 weeks big-fix release cycle, most likely M.F.8 will be the last one) we rebase `release/M.F-dev` in master/default branch and merge without squash to preserve all particular development and contributors agnoligemnts
4. if all the above was done, we are ready for release-candidate (RC).

**Friendly suggestion:** push time to time your breach to the origin (Github) which will trigger a full build and you may discover eventual issue sooner than at the end of your cherry-picking, good commit count is 2-3. This is recommended especially you have to solve some collision while this cherry-picking...

Let's assume a model situation when we have only three bug-fix releases and after `1.1.3` there shall be feature release `1.2.0` and `..` denotes rebase instead of direct graph connection
```
TAG:                   1.1.0              1.1.1                1.1.2               1.1.3                     1.2.0
                        |                   |                    |                   |                         |
master:  ---f1----f2----f3---b1---b2--------b3---------b4---b5---b6-------------b7---b8---f4-f5-f6---f8---b8---b9---
                        |                   |                    |                        |
release/1.2-dev:         \------------f4     \-f4--f5              \-f4-f5--f6            |
                                       \......./    \................/../    \.........../
```

## Make a release

### Pre-release requirements/assumptions

As described in the Release strategy above we are merging all PR to the default/master branch. 
We need to make sure that during PR review all points from both checklists ([before submitting](https://github.com/PyTorchLightning/pytorch-lightning/blob/master/.github/PULL_REQUEST_TEMPLATE.md#before-submitting) and [PR review](https://github.com/PyTorchLightning/pytorch-lightning/blob/master/.github/PULL_REQUEST_TEMPLATE.md#pr-review)) are addressed.

**Optional:** At this moment we do not use any automatic merging so the final merge to master is performed by a PL core contributor and at this time he has to check that the PR has assigned a release version according to milestone and label resolution - meaning if PR is indicated as bugfix aka `1.0.x` milestone and has `bug/fix` label it shall be added to open release, e.g. `1.0.7`.

The eventually had part can be rebasing feature branch on top of master. Ideally, the bug-fixes shall be minimal so any features or refactorings shall land smoothly.
Also, we shall make frequent rebasing on the master to minimize misalignment reduces the final work on resolving potential conflicts

### Feature/Bugfix release

Both are simple as we are releasing from the master/default nd at ll time we shall have the master branch green - all checks passing.
The only difficulty is filtering changelog by notes/commits which were already released as part of any previous bugfix release.

**Sanity checks:**
- _Feature release:_ actual changelog and most notes shall be in **Added** or **Changed** eventually **Deprecated/Removed**._
- _Bugfix release:_ section **Added** in actual changelog shall be almost empty and most notes shall be in **Fixed** section._

FYI, we are actually working on some semi-automatic workflow that would take the last commit, check whether it is a candidate to ongoing bugfix release and create a secondary PR to this release branch.

## Publish a Release

1. Check that all tests are passing and all badges are fine - green
2. Double-check the docs (even we have docs build among check it is better to check `latest` [build](https://pytorch-lightning.readthedocs.io/en/latest/))
3. Set the release version in `__init__`
4. Check that you have included all substantial changes in [CHANGELOG.md](https://github.com/PyTorchLightning/pytorch-lightning/blob/master/CHANGELOG.md) together with release number and date (and remove redundant blank lines in list)
5. _[optional]_ Create `sdist` locally and check if the attached package decoration (it is generated from our Readme) is correct and all images are shown
6. Finally, [create the release](https://github.com/PyTorchLightning/pytorch-lightning/releases/new) which is automatically pushed to `pip`
7. Open [Read-The-Docs](https://readthedocs.org/projects/pytorch-lightning/) and check that build was triggered (atm it shall be automated on RTD side)

### Release notes

The release notes shall be composed of the following three sections:
- The key changes, some short description of highlights of this release
- Detail changes - we simply take the related section from CHANGELOG
- Contributors - parade all PR's authors who contributed to this release, you can use [this script](https://gist.github.com/Borda/b28407a02750815f183ecc3d7d02b0b3)

### After the release

- do any promo as needed...
- add me section to CHANGELOG and keep in mind that already created PRs are adding their changes to past releases which shall be moved to the new unreleased section...

Disclaimer, this is an internal guideline document so if you have some more question or suggestion, please talk to @Borda or @edenlightning 