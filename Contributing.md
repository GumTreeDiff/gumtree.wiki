We welcome new contributors to GumTree. On this page, we list several information of interest for GumTree's developers.

# Recommended tools

We recommend GumTree developers to use IntelliJ as it is the only IDE we tested that is capable of a smooth integration with our Gradle build chain. To run the CLI from the source tree, use the distribution project's `run` task, for example: `./gradlew :dist:run --args='webdiff v0.java v1.java'`.

# Release policy

GumTree is released regularly. The versions number follow the [semantic versioning scheme](https://semver.org/). Each release is associated to a tag in the `main` branch. Non-beta major releases are associated to a name. The current list of releases is [here](https://github.com/GumTreeDiff/gumtree/releases).

Since we do not currently have enough manpower to maintain multiple stable releases, whenever a new major release is handed-out, the maintenance stops on the previous release.

# Branch policy

All development happen on the `main` branch. Specific releases are associated to tags. Tags are named using semantic versioning (i.e. `v2.0.1`).

# Code policy

GumTree has strict coding style policies enforced using Checkstyle. To check whether your code is compliant, run `./gradlew check` from the repository root (on Windows, use `gradlew.bat check`).

# Commit messages

Commit messages should follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) format: `<type>[optional scope]: <description>`. Common types include `feat`, `fix`, `docs`, `refactor`, `test`, `build`, `ci`, and `chore`; for example, `fix(core): handle empty trees`.

The current GitHub build workflows skip the build when the commit subject starts with `doc` or contains `[no ci]`. Use `[no ci]` only when intentionally skipping CI; documentation commits using a `docs:` subject are also skipped.

# Release

GumTree publishes Maven artifacts to Maven Central, release distributions to GitHub Releases, and a Docker image to Docker Hub.

[Docker image](https://hub.docker.com/r/gumtreediff/gumtree) builds are run by the scheduled nightly workflow and can also be triggered manually from `main`; images are not deployed for every commit.

Snapshot Maven artifacts are published to Maven Central weekly from the scheduled workflow when the project version ends in `-SNAPSHOT`.

To make a release:

1. Set `projectsVersion` in the root `build.gradle` to the intended non-`SNAPSHOT` version and add the matching `## v<version>` section to `CHANGELOG.md`.
2. Commit and push those release changes.
3. Create and push a `v<version>` tag pointing to that commit:

   ```
   git tag -a vX.Y.Z -m "Release X.Y.Z"
   git push origin vX.Y.Z
   ```

The release workflow proceeds only when the tag exactly matches `v` plus the non-`SNAPSHOT` version in `build.gradle`. It builds the distribution, publishes the Maven artifacts through Sonatype to Maven Central, and creates a GitHub Release. Afterward, bump the project version to the next `-SNAPSHOT` version in a follow-up commit.