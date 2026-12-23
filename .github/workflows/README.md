# Workflow list

- [validate-json](#validate-json-workflow)
- [release-python-package](#release-python-package-workflow)
- [publish-python-package](#publish-python-package-workflow)
- [automatic-cherry-pick](#automatic-cherry-pick-workflow)

## validate-json workflow

This workflow validates JSON (`*.json`) against a given schema (`*.schema.json`), provided they are in the same directory.

### Inputs

| Name | Type | Description | Required | Default | Example |
| ---- | ---- | ----------- | -------- | ------- | ------- |
| src | string | A directory that contains both the `*.json` and `*.schema.json` files | false | '.' | './config' |

### Outputs

There are no explicit outputs for this workflow.

However, it does return job failure/success based on the result of the schema validations.

### Examples

```yaml
jobs:
  validate:
    uses: access-nri/actions/.github/workflows/validate-json.yml@main
    with:
      src: 'config'
```

## release-python-package workflow

This workflow calls [publish-python-package](#publish-python-package-workflow) to build and publish a pure Python package distribution on Pypi and Anaconda.org. Then, it creates a GitHub release with the built distributions and the Conda package and recipe attached as artifacts.

### Version and tag selection

- When the calling workflow is triggered by a tag push, that exact tag is used for the release.
- For other events, the version is read from `[project].version` in `pyproject.toml`. If the version is missing, the workflow fails. Otherwise, an annotated tag with that version is created and pushed before publishing.
- No version prefix is added. Projects with a dynamic version (`dynamic = ["version"]` in `pyproject.toml`) should use a tag-push trigger.

### Version check
Version check is automatically performed using the [version-check](https://github.com/ACCESS-NRI/actions/blob/main/.github/actions/version-check/README.md) action.
To control this, use the `validate-version`, `version-scheme` and `version-prefix` inputs.

### Inputs

| Name | Type | Description | Required | Default | Example |
| ---- | ---- | ----------- | -------- | ------- | ------- |
| pyproject-toml-dir | string | The directory containing `pyproject.toml`, relative to the repository top-level directory | NO | `.` | `path/to/pyproject/dir` |
| pypi-package | bool | Whether to publish the Python package to PyPI | NO | `true` | `false` |
| conda-package | bool | Whether to build and publish the Conda package to Anaconda.org | NO | `true` | `false` |
| dry-run | bool | Useful for testing releases. Build packages without publishing, creating a tag, or creating a GitHub release. The proposed tag and release are logged instead | NO | `false` | `true` |
| validate-version | bool | Whether to validate the package version using access-nri's [version-check](https://github.com/ACCESS-NRI/actions/blob/main/.github/actions/version-check/README.md) action | NO | `true` | `false` |
| version-scheme | bool | The version scheme to use when validating the package version (choices: `semver`, `semver-major-minor`). Default is `semver`. Not considered if validate-version is set to `false` | NO | `semver` | `semver-major-minor` |
| version-prefix | bool | The prefix to use when validating the package version (e.g., `v` for versions like `v1.2.3`). Not considered if `validate-version` is set to `false`. | NO | | `v`, `dev` |

At least one of `pypi-package` or `conda-package` must be `true`.

### Outputs

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| python-artifact-name | string | The name of the artifact containing the built Python packages. Empty when `pypi-package` is `false` | `python_package` |
| conda-artifact-name | string | The name of the artifact containing the built Conda packages and recipe. Empty when `conda-package` is `false` | `conda_package` |

### Usage

> [!IMPORTANT]
> This workflow sets the PyPI token, Anaconda token, and Anaconda username using the calling repository's secrets `PYPI_TOKEN`, `ANACONDA_TOKEN` and `ANACONDA_USERNAME`, respectively.
> Make sure to define these secrets in the calling repository, and to call this workflow with `secrets: inherit`.

#### Basic Usage

```yaml
on:
  push:
    tags:
      - '**'

jobs:
  release:
    uses: access-nri/actions/.github/workflows/release-python-package.yml@main
    secrets: inherit
    permissions:
      contents: write
```

#### Test a package release without publishing anything
```yaml
on:
  push:
    tags:
      - '**'

jobs:
  release:
    uses: access-nri/actions/.github/workflows/release-python-package.yml@main
    secrets: inherit
    permissions:
      contents: write
    with:
      dry-run: true
```

## publish-python-package workflow

> [!WARNING]
> For an out-of-the-box python package release workflow, which includes a GitHub Release and tag, consider using [release-python-package](#release-python-package-workflow) instead.

This workflow builds and publishes a pure python package distribution on Pypi and Anaconda.org.

> [!IMPORTANT]
> This workflow only works for pure Python projects, where the built distribution is compatible with any supported Python version or architecture.

> [!IMPORTANT]
> This workflow sets the PyPI token, Anaconda token, and Anaconda username using the calling repository's secrets `PYPI_TOKEN`, `ANACONDA_TOKEN` and `ANACONDA_USERNAME`, respectively.
> Make sure to define these secrets in the calling repository, and to call this workflow with `secrets: inherit`. For more details, see [Usage](#usage).

> [!NOTE]
> This workflow does not support [PyPI Trusted Publisher](https://docs.pypi.org/trusted-publishers/) technology, as [it cannot be used within a reusable workflow at this time](https://github.com/pypa/gh-action-pypi-publish?tab=readme-ov-file#trusted-publishing). Therefore, a PyPI token is required to publish to PyPI.

### About
This workflow builds a Python wheel and source tarball from the project’s `pyproject.toml`, generates a conda recipe using [Grayskull](https://github.com/conda/grayskull), and builds the corresponding conda package. It then publishes the wheel to PyPI and the conda package to Anaconda.org. It also uploads the `python-package` and `conda-package` artifacts, containing the python packages, and conda packages and recipe, respectively.

### Inputs

| Name | Type | Description | Required | Default | Example |
| ---- | ---- | ----------- | -------- | ------- | ------- |
| pyproject-toml-dir | string | The directory where the `pyproject.toml` file is located, relative to the repository top-level directory. | NO | `.` | `path/to/pyproject/dir` |
| pypi-package | bool | Whether to create the Python wheel and publish it to PyPI. | NO | `true` | `false` |
| conda-package | bool | Whether to create the Conda package and publish it to Anaconda.org. | NO | `true` | `false` |
| dry-run | bool | Whether to perform a dry run without actually publishing the package. This can be useful for testing the publishing workflow. | NO | `true` | `false` |

### Outputs

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| python-artifact-name | string | The name of the artifact containing the built python packages; empty when `pypi-package` is `false` | `python_package` |
| conda-artifact-name | string | The name of the artifact containing the built conda packages and recipe; empty when `conda-package` is `false` | `conda_package` |

### Usage

> [!IMPORTANT]
> This workflow sets the PyPI token, Anaconda token, and Anaconda username using the calling repository's secrets `PYPI_TOKEN`, `ANACONDA_TOKEN` and `ANACONDA_USERNAME`, respectively.
> Make sure to define these secrets in the calling repository, and to call this workflow with `secrets: inherit`.

#### Basic usage
```yaml
jobs:
  publish_python_package:
    uses: access-nri/actions/.github/workflows/publish-python-package.yml@main
    secrets: inherit
```

## automatic-cherry-pick workflow

This workflow cherry-picks commits from a merged pull request into one or more other branches, and opens a pull request for each target branch. It is used within workflows triggered by a `!cherry-pick` command left as a comment on the merged pull request.

### Command

Comment on a merged pull request with:

```
!cherry-pick <commit_1> <commit_2> ... <commit_n> into <branch_1> <branch_2> ... <branch_n>
```

Only the first line that starts with `!cherry-pick` is used, so the command can be preceded or followed by other text.

### Inputs

There are no inputs for this workflow.

### Outputs

There are no explicit outputs for this workflow.

However, it does comment on the pull request with the result of each cherry-pick, and opens a pull request for each successful one.

### Usage

> [!IMPORTANT]
> This workflow signs the cherry-picked commits using the calling repository's secrets `GH_ACTIONS_BOT_GPG_PRIVATE_KEY` and `GH_ACTIONS_BOT_GPG_PASSPHRASE`, and sets the committer using the variables `GH_ACTIONS_BOT_GIT_USER_NAME` and `GH_ACTIONS_BOT_GIT_USER_EMAIL`.
> Make sure to define these secrets and variables in the calling repository, and to call this workflow with `secrets: inherit`.

> [!NOTE]
> The calling workflow must be triggered on `issue_comment` events of type `created`. Comments on issues, and comments that don't contain `!cherry-pick`, are skipped.

#### Basic usage

```yaml
on:
  issue_comment:
    types: [created]

jobs:
  cherry-pick:
    uses: access-nri/actions/.github/workflows/automatic-cherry-pick.yml@main
    secrets: inherit
    permissions:
      contents: write
      pull-requests: write
```

#### Example command

```
!cherry-pick 1a2b3c4 5d6e7f8 into release-1.0 release-1.1
```

This opens two pull requests: one cherry-picking `1a2b3c4` and `5d6e7f8` into `release-1.0`, and one into `release-1.1`.
