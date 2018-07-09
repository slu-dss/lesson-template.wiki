## Layout
`README` files should be laid out in the following manner:

```
|-- <heading>
|-- <lesson badges>
|
|-- ## Lesson Overview
|     |-- ### Objectives
|     |-- ### Lesson Resources
|     |-- ### Extra Resources
|
|-- ## Access Lesson
|
|-- ## Contributor Code of Conduct
|
|-- ## About the SLU DSS
|     |-- ### <seminar>
|     |-- ### About the SLU Data Science Seminar
|     |-- ### Saint Louis University
```

The heading should contain a first level markdown heading (e.g. `#`), the repository name, and the `html` for adding our logo as a right aligned image.

## Lesson Badges
Under the heading, the `README` should include metadata badges that can be used to readily identify where the lesson fits in our curriculum and what its development status is.

### Seminar
Seminar badges should be bright green and include the seminar title in lower case letters:

```
![](https://img.shields.io/badge/seminar-reproducible%20research%20with%20r-brightgreen.svg)
```

![](https://img.shields.io/badge/seminar-reproducible%20research%20with%20r-brightgreen.svg)

Seminar badges should link to the seminar description on our webpage.

### Lesson Status
Lesson status badges should link to this wiki page.

#### Needs Revision
Lessons tagged as needing revision are those that have not been updated to the current lesson template **or** those that there is agreement that the content needs significant alteration.

```
![](https://img.shields.io/badge/lesson%20status-needs%20revision-lightgrey.svg)
```

![](https://img.shields.io/badge/lesson%20status-needs%20revision-lightgrey.svg)

#### Under Development
Lessons tagged as under development are currently being upgraded by a maintainer.

```
![](https://img.shields.io/badge/lesson%20status-under%20development-red.svg)
```

![](https://img.shields.io/badge/lesson%20status-under%20development-red.svg)

#### Draft
Lessons tagged as draft are being reviewed by the organizing team.

```
![](https://img.shields.io/badge/lesson%20status-draft-orange.svg)
```

![](https://img.shields.io/badge/lesson%20status-draft-orange.svg)

#### Stable
Lessons tagged as stable have been upgraded and have no serious concerns at this time.

```
![](https://img.shields.io/badge/lesson%20status-stable-brightgreen.svg)
```

![](https://img.shields.io/badge/lesson%20status-stable-brightgreen.svg)

#### Archived
Lessons tagged as archived are not being currently maintained or used for teaching.

```
![](https://img.shields.io/badge/lesson%20status-archived-blue.svg)
```

![](https://img.shields.io/badge/lesson%20status-archived-blue.svg)

### Repository Status
After the lesson status badge, we should include a badge that readily identifies the release version of the lesson and when the last commit was made:

```
![](https://img.shields.io/github/release/slu-dss/lesson-template.svg?label=version)
```

![](https://img.shields.io/github/release/slu-dss/lesson-template.svg?label=version)

```
![](https://img.shields.io/github/last-commit/slu-dss/lesson-template.svg)
```

![](https://img.shields.io/github/last-commit/slu-dss/lesson-template.svg)

The version badge should link to the repository's release page (i.e. `https://github.com/slu-dss/lesson-template/releases`). The last commit badge should link to the commit history page (i.e. `https://github.com/slu-dss/lesson-template/commits/master`).

## Lesson Overview
Before the objectives, there should be a few sentences that give a basic overview of what the lesson covers.

### Objectives
This section should contain an enumerated list that spells out what students should expect to be able to do by the end of the lesson. [This list of learning outcome action verbs](https://www.mnstate.edu/assess/poa/actionverbs.aspx) is a helpful place to start in terms of brainstorming objectives.

### Lesson Resources
This section should link to key files in the repository, including:

* The `SETUP.md` file
* The `notebook/` directory
* The lesson slides
* The `references/` directory
* The `challenge/` directory

In general, this section should follow the boilerplate language provided below with an updated hyperlink for the slides:

```
* The [`SETUP.md`](/references/SETUP.md) file in the [`references/`](/references) directory contains a list of packages required for this lesson
* The [`notebook/`](/notebook) directory contains a sample notebook and a completed notebook that emulate the template we use during lessons
* The [lesson slides]() provide an overview of the lesson's main concepts
* The [`references/`](/references) directory also contains other notes on changes to the repository, key topics, terms, data sources, and software
* The [`challenge/`](/challenge) directory contains some additional problems to test yourself with along with a completed notebook with solutions
```

### Extra Resources
This section should link to any external resources, such as:

* package websites
* RStudio cheat sheets
* `R` for Data Science or other open access chapters
* relevant blog posts

## Access Lesson
This section should help participants easily download the lesson materials using the `usethis` package. It should contain some basic introductory text followed by sample code that can be copied-and-pasted into the `R` console.

```
## Access Lesson
To easily access the lesson materials, you can use the `usethis` package to download them to your `Desktop`:
```

Below the introduction text, there should be a code block with the following syntax, updated appropriately for the given lesson:

```r
usethis::use_course("https://github.com/slu-dss/lesson-template/archive/master.zip")
```

## Contributor Code of Conduct
Each `README.md` should include a link to the lesson's contributor code of conduct:

```
Please note that this project is released with a [Contributor Code of Conduct](CONDUCT.md). By participating in this project you agree to abide by its terms.
```

## Boilerplate
The bottom of each `README` file should contain boilerplate descriptions of the seminar the lesson is a part of, the SLU DSS, and Saint Louis University.

### Seminar
Each seminar should have a boilerplate description of its overarching goals. This should be included under the `About the SLU DSS` heading in the `README`. **These exist for some of the seminars but not all of them.**

### SLU DSS
Under the seminar boilerplate should be our boilerplate description of the DSS. **The boilerplate for most lessons is out of date.**

```
### About the SLU Data Science Seminar
The [SLU Data Science Seminar](https://slu-dss.githb.io) (DSS) is a collaborative, interdisciplinary group at Saint Louis University focused on building researchers’ data science skills using open source software. We currently host seminars focused on the programming language R. The SLU DSS is co-organized by [Christina Gacia, Ph.D.](mailto:christina.garcia@slu.edu), [Kelly Lovejoy, Ph.D.](mailto:kelly.lovejoy@slu.edu), and [Christopher Prener, Ph.D.](mailto:chris.prener@slu.edu}). You can keep up with us here on GitHub, on our [website](https://slu-dss.githb.io), and on [Twitter](https://twitter.com/SLUDSS).
```

### Saint Louis University
We use SLU's standard boilerplate language along with a right aligned logo that should be contained within the `img/` directory of each repo. **The boilerplate for most lessons is out of date and missing the logo itself.**

```
### About Saint Louis University <img src="/img/sluLogo.png" align="right" />
Founded in 1818, [Saint Louis University](http://www.slu.edu) is one of the nation’s oldest and most prestigious Catholic institutions. Rooted in Jesuit values and its pioneering history as the first university west of the Mississippi River, SLU offers nearly 13,000 students a rigorous, transformative education of the whole person. At the core of the University’s diverse community of scholars is SLU’s service-focused mission, which challenges and prepares students to make the world a better, more just place.
```