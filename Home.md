Welcome to the openmmtools wiki!

# How to create a release 

1.  Create a PR to make necessary changes 
1.  Make sure that `docs/releasehistory.rst` is current and mentions relevant PRs that have been merged in.
1.  Make sure the README is updated (**This is easy to forget**)
1.  Merge in PR
1.  Locally checkout master and tag it `git tag -a vX.Y.` (follow [semantic versioning](https://semver.org/))
1.  Push tags `git push --tags`
1.  Create a *draft* release [here](https://github.com/choderalab/openmmtools/releases/new) and select the tag that you pushed.
1. The release title should be the `version - {major new feature|bugfix}` depending on if the release has a major new feature or is a bugfix.
1. The description should be a summary of the changes mentioned in `docs/releasehistory.rst`.
1. Have another maintainer look at the draft release.
1. Finally hit the `publish release` button. The feedstock [here](https://github.com/conda-forge/openmmtools-feedstock) will see that there has been a version bump and build the new version so that it is available on `conda-forge`.

