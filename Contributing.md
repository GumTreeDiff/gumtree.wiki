We welcome new contributers to GumTree. The process we use is the following:
# Branch policy

## Master branch

* The `master` branch is always compilable and deployable and contains all gumtree releases.
* Specific releases are associated to tags. Tags are named using semantic versioning.
* Bugfixes are directly commited to the `master` branch.

## Develop branch

* Development takes place on the `develop` branch.
* New features are developed in dedicated branches. These branches are then pull-requested into `develop` and peer-reviewed before integration.

# Preparing a new release

```
mvn versions:set -DnewVersion=NEW_VERSION
```