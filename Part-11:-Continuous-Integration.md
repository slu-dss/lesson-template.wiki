All lesson repositories should have their completed notebooks (the main lesson notebook, the challenge notebook, and any extra notebooks) tested using continuous integration services.

## What is continuous integration?

[Continuous integration](https://en.wikipedia.org/wiki/Continuous_integration) (or "CI") services provide a way to test deployed software. For our purposes, they create a virtual environment where various versions of `R` are installed across different operating systems. Once installed, all of the required packages for a lesson are downloaded and installed. 

CI services can also be used to test the code included in a repository. Once the required packages are installed, the completed notebooks are knit to make sure the code works with the latest installations of the required software.

The CI build is triggered each time you `git push` to a repository for which continuous integration is enabled. So, if you make a number of pushes, the testing queue will get backed up!

Since these tests occur both for different operating systems and different versions of R, each `git push` results in (currently) 14 different iterations of `R` and operating system combinations being tested, with packages installed and notebooks knit for each of these iterations. 

## CI Services

We currently use two CI services - [Travis-CI](https://travis-ci.org) and [AppVeyor](https://www.appveyor.com). Travis supports testing on Linux and macOS while Appveyor supports testing on Windows and Linux (though we only use the Windows testing features).

## Required files
To enable testing, we need to make sure that two required files are in the top-level of the repository.

### .travis.yml
This file is required for testing of repositories using [Travis-CI](https://travis-ci.org). This file should be used to test any complete notebooks (the main lesson notebook, the challenge notebook, and any extra notebooks). We currently allow the `devel` (i.e. development) version of `R` to fail on macOS - there are some issues that are systemic with Travis and `r-devel`. We've retained it, however, so that once those issues are resolved we can integrate it into our testing. The only updates that should be needed to this file are on lines 21 and 22. **This file is not present in any of our lessons.**

### appveyor.yml
This file is required for testing of repositories using [AppVeyor](https://www.appveyor.com). This file should be used to test any complete notebooks (the main lesson notebook, the challenge notebook, and any extra notebooks). The only updates that should be needed to this file are on lines 60 and 61. **This file is not present in any of our lessons.**