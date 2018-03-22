All lesson repositories should have their completed notebooks (the main lesson notebook, the challenge notebook, and any extra notebooks) tested using continuous integration services.

## What is continuous integration?

This file is required for testing of repositories using [Travis-CI](https://travis-ci.org), which is a [continuous integration](https://en.wikipedia.org/wiki/Continuous_integration) service. Travis gives us the ability to test our lesson code and the installation of all dependencies any time a commit is made to GitHub. Our code is tested using different builds of `R` on both macOS and Linux. The only part of this file that should be modified should be the `script` section that lists which files need to be executed after dependencies are installed.