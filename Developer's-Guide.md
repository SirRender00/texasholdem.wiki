Welcome to the **texasholdem** developer's guide!

# Contributing
Want a new feature, found a bug, or have questions? Feel free to add to our issue board on Github! [Open Issues](https://github.com/SirRender00/texasholdem/issues).

We welcome any developer who enjoys the package enough to contribute! Please message me at evyn.machi@gmail.com if you want to be added as a contributor.

# Local Developing & Testing
We prefer using [poetry](https://python-poetry.org/docs/) for building, testing, and publishing.

## Build & Test
Update the `poetry.lock` file and install the project with
```bash
poetry update
```

To test the package
```bash
poetry run pytest
```

To lint the package
```bash
poetry run pylint texasholdem/ test/
```

## Branching Model
The `main` branch is the latest developmental branch which includes the most recent commits for new features / incremental updates for new features.

In addition to the `main` branch, we have `release` branches of the form `{major}.{minor}`, e.g. `0.1`, `1.2`. These versions represent adding a new supported feature to the package for release. We generally bump the minor version for new features and the major version for major changes and breaking changes. 

## Adding a New Feature
To add a new feature, developers make a topic branch based off the `main` branch, and make a PR against the same that contains 1 commit with the feature. Generally, most PRs and features should have an issue number associated with it with few, rare exceptions.

### Definition of Done
When a PR is opened, we require the following in order to merge:

- An issue is mentioned and linked
- 1 approving review has been made
- All status checks pass

# Releasing a New Version

## Release Process
Say the current version of the package in [pypi](https://pypi.org/project/texasholdem/) is `0.6.2` and we want to release `0.7.0`. By convention, the versioning of the package should already be setup (See 

### Release Version in Github

### Version Bumping
The version numbers in the package should already be set at this point.

## Fixes & Backports