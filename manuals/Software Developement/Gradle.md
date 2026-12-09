# Introduction

- [Official website](https://gradle.org/)
- [Wikipedia](https://en.wikipedia.org/wiki/Gradle)

Gradle is a build automation tool for languages of the Java Virtual Machine (JVM), but also for other languages like C++ or JavaScript.

Unlike the vast majority of build tools, gradle is typically not installed and then run as a command-line tool, but rather executed through a Gradle wrapper script writen in a shell script language for each supported platform. The purpose of this approach is to hard-code the Gradle version used for the project, preventing any version conflicts.


# Project Structure

- [Tutorial](https://docs.gradle.org/current/userguide/gradle_basics.html#sec:gradle_project_structure) (incomplete structure)
- [Reference](https://docs.gradle.org/current/userguide/directory_layout.html#dir:project_root)

Gradle use the following files and directories under the project root directory (incomplete list):

- 📁 `.gradle`: Gradle's local cache and build-related files
- 📁 `gradle`: contains Gradle wrapper files and scripts
- 🖹 `build.gradle` or `build.gradle.kts`: the main build script for the project
- 🖹 `gradle.properties`: Gradle configuration properties
- 🖹 `gradlew` and `gradlew.bat`: the Gradle wrapper scripts for Unix and Windows
- 🖹 `settings.gradle` or `settings.gradle.kts`: the settings file defining the project structure and included modules

The `*.kts` files are Kotlin-based Gradle scripts, as opposed to the Groovy-based `*.gradle` files.