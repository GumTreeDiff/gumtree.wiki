We welcome new contributors to GumTree. On this page, we list several information of interest for GumTree's developers.

# Recommended tools

We recommend GumTree developers to use IntelliJ as it is the only IDE we tested that is capable of a smooth integration with our Gradle build chain. To debug gumtree, it is recommended to use the run task with the params property (i.e. `./gradlew run -Pparams="['webdiff', 'v0.java', 'v1.java']"` or `./gradlew run --args='webdiff v0.java v1.java'`).

# Release policy

GumTree is released regularly. The versions number follow the semantic versioning scheme. Each release is associated to a tag in the master branch. Releases are associated to a name. The current list of releases is [here](https://github.com/GumTreeDiff/gumtree/releases).

Since we do not currently have enough manpower to maintain multiple stable releases, whenever a new major release is handed-out, the maintenance stops on the previous release.

# Branch policy

## Master branch

* The `master` branch is supposed to be always working and contains all gumtree releases.
* Specific releases are associated to tags. Tags are named using semantic versioning.
* Bugfixes are directly committed to the `master` branch.

## Develop branch

* Development takes place on the `develop` branch.
* New features are developed in dedicated branches. These branches are then pull-requested into `develop` and peer-reviewed before integration.

# Code policy

GumTree has strict coding style policies. There are enforced using checkstyle. To check if you code is compliant, use the command `gradle check`.

# Commit messages

Commit messages should follow the [conventional commit](https://www.conventionalcommits.org/en/v1.0.0/) specification. In addition, we have implemented a set of additional keywords that can have an effect on the continuous integration (CI) process:

- `[no ci]`: skips the CI
- `[snapshot]`: deploys a snapshot maven package corresponding to the commit

# Preparing a new release

Releasing a snapshot is as hard as putting `[snapshot]` in the commit message. You can also use `./gradlew publish` manually.

To release a real release, you have to first merge `develop` into `master`, then choose a version number (of course without a trailing `-SNAPSHOT`), and change it in the `build.gradle` file. The best is to do all that in the merge commit. Then commit the changes and tag them with the version number. Finally, performs a new commit in `develop` to place a new version number. Don't forget to push the tag to have the CI deploying the release.

```
git checkout master
git merge develop
git tag vX.Y.Z -m "vX.Y.Z"
git push --tags
```