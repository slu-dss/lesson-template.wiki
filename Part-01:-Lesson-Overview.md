## What is a lesson?

Each lesson for SLU DSS is a part of a seminar, which is a group of lessons organized around a core theme. We currently have six seminars that we have developed content for:

1. Reproducible Research with `R`
2. Data Wrangling in `R`
3. Plots and Figures in `R`
4. Building Linear Models in `R`
5. Mapping Data in `R`
6. Functions and Packages in `R`

Seminars typically have four lessons. Each lesson is designed to be delivered in an hour-long session.

In addition to these six seminars, we annually host a single, two hour seminar that borrows elements from a number of lessons. This seminar, "Accessible Data Analysis", is organized as a standalone lesson.

## How are lessons organized?

Each lesson has a corresponding GitHub repository. We are currently revising each lesson so that it contains the following key items:

* A **`README.md`** file that describes the lesson's objectives, `R` packages it requires, and provides links to additional resources.
* An **R project** (`.Rproj`) file that participants can use to easily access lesson materials.
* Any **data** that is required, *though we prioritize using data available in packages.*
* An **R notebook** written in the style of [literate programming](https://en.wikipedia.org/wiki/Literate_programming) that contains narrative text that explains the particulars of a topic, provides example code, and provides empty code blocks for participants to practice in.
   * A complete version of the R notebook that contains all code, including the solutions to the empty areas provided for participant practice.
* A set of **slides** (like these!) made with `xaringan` that give a high level overview of the lesson.
* A **challenge** for students to complete after the lesson if they want to practice, and a corresponding set of replication code for students to check their own work.

Lessons should be developed so that participants walk through a notebook with the facilitator(s) during the session. Slides are provided as supplemental material and to keep notebooks easy to follow during sessions. A completed notebook should be provided along with a challenge designed for students to complete afterwards if they wish.

## How should lessons be named?

Through the spring of 2018, our lesson repositories were named for the semester they took place in (e.g. `spring-2018-seminar-01`. As we transition to new lesson formats, we are re-naming our lessons so that they are more descriptive and no longer tied to a particular time point. Here are example names for the first lesson in each seminar:

1. Reproducible Research with `R` - `research-01`
2. Data Wrangling in `R` - `data-wrangling-01`
3. Plots and Figures in `R` - `plotting-01`
4. Building Linear Models in `R` - `statistics-01`
5. Mapping Data in `R` - `mapping-01`
6. Functions and Packages in `R` - `functions-01`