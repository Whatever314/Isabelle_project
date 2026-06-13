This is the scala/java source code of Isabelle for learning purposes. It is generated using `isabelle scala_project` command and then fixed some frictions to make it work in IDEs like VSCode.

> NOTE: This codebase is not intended for development.

# Getting Started
1. setup [Metals](https://scalameta.org/metals/docs/editors/overview.html/) for your ide
   - VSCode: install [Scala (Metals) extension](https://marketplace.visualstudio.com/items?itemName=scalameta.metals)
2. switch to the branch of the Isabelle version you want to explore, e.g. `git switch 2025`
2. create `gradle.properties`:
```
isabelle_home=absolute/path/to/Isabelle/Installation
```
Then intelliSense should work and you can start navigating the codebase.
