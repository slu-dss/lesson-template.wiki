The `.github/` directory contains files related to GitHub's [community standards](https://opensource.guide/starting-a-project/#launching-your-own-open-source-project). Two of these files, the `LICENSE` and the `README`, are stored in the top-level of the repo. The remaining files are stored in `.github/`. **None of our lessons contain this directory or these files.**

## Code of Conduct
All of our repos should contain the same boilerplate [code of conduct](https://opensource.guide/code-of-conduct/). The code of conduct's goal is to spell out expectations for community members. The code of conduct we use is adapted from the [Contributor Covenant](https://www.contributor-covenant.org), [version 1.4](https://www.contributor-covenant.org/version/1/4/code-of-conduct.html). This has become a standard code of conduct within the `R` community. **This should not need any edits.**

## Contributing Guidelines
The `CONTRIBUTING.md` file contains instructions for community members on how to help maintain our lessons. This document walks readers through opening an issue, forking the repo, making changes, and opening a pull request. **The new version should only need two edits to the reference links at the bottom of the document.**

## Issue Templates
All issue templates should be stored in the `ISSUE_TEMPLATE/` subdirectory. **These can be copied directly with modification to the links to other `.github/` files.**

### Bug reports
The bug report template should have the following information:

* Title - `Bug report`
* Description - `Create a report to help us address a problem`
* [Template content](https://github.com/slu-dss/lesson-template/blob/master/.github/ISSUE_TEMPLATE/bug_report.md)

### Feature request
The feature request should have the following information:

* Title - `Feature request`
* Description - `Suggest an idea for this lesson`
* [Template content](https://github.com/slu-dss/lesson-template/blob/master/.github/ISSUE_TEMPLATE/feature_request.md)

### Other inquiry
The other inquiry should have the following information:

* Title - `Other inquiry`
* Description - `Ask a question or give us some feedback`
* [Template content](https://github.com/slu-dss/lesson-template/blob/master/.github/ISSUE_TEMPLATE/other-inquiry.md)

## Pull request template
In addition to the three issue templates, we also include a [pull request template](https://github.com/slu-dss/lesson-template/blob/master/.github/PULL_REQUEST_TEMPLATE.md) in the `.github/` subdirectory. **This can be copied directly with modification to the links to other `.github/` files.**

## labels.json
Adding issue labels manually to GitHub is tedious, so we use `github-label-sync`, a [command line utility](https://www.npmjs.com/package/github-label-sync) from the Financial Times. To install, first make sure the latest version of node.js is installed:

```bash
node -v
```

If that command returns a version number, you can install `github-label-sync`. If not, you will need to [install node first](https://nodejs.org/en/). Once, you are ready, enter the following into your console to install `github-label-sync`:

```bash
npm install -g github-label-sync
```

You may have to run the installation command with root permissions enabled if you get permissions errors:

```bash
sudo npm install -g github-label-sync
```

Once `github-label-sync` is installed, you can use the `labels.json` file in the `.github/` subdirectory as a template. The `xxxx` needs to be replaced with a [GitHub access token](https://help.github.com/articles/creating-a-personal-access-token-for-the-command-line/).

```bash
# change working directory to repo
cd lesson-template

# apply labels
github-label-sync --access-token xxxx --labels .github/labels.json slu-dss/lesson-template
```

Support for label descriptions are still in beta, and `github-label-sync` does not support them yet.