# Developer Guide

## Table of Contents
<!--ts-->
* **Our Repo**
   * [Coding standards](#coding-standards)
   * [Code workflow diagram](#code-workflow-diagram)
   * [Main project board](#main-project-board)
 * **Working with synthea**
   * [Outputs](#outputs)
     * [Log files](#log-files)
     * [Output files](#output-files)
   * [Configurations](#configurations)
<!--te-->

## Our Repo

### Coding standards

- Comment all functions
- Pep standards and lint choice (TBD - devs help me here)
- Most code changes should be done on branches with pull requests managed on GitHub
  - Creating a new local branch named my-new-branch:
    - _git checkout -b my-new-branch_
  - Push your branch to the remote repository (for the first time):
    - _git push --set-upstream origin my-new-branch_
  - Push updates on your branch to the remote repository:
    - _git push origin my-new-branch_
  - When ready, create a pull request:
    - [GIT HUB LINK](https://github.com/orchid-initiative/synthetic-database-project/pulls)

### Code workflow diagram

- (As of date: Oct 2023)

![image](https://github.com/orchid-initiative/synthetic-database-project/assets/106410329/6d9bca67-05c3-4e28-89b4-07f4914701c7)

### Main project board

- We have summarized the tasks in a Kanban Board found here:
[Project Board](https://github.com/orgs/orchid-initiative/projects/7)

## Working with synthea

### Outputs

#### Log files

- You will find full_synthea_stdout_[date]_[time].txt in the project directory
  - This is a raw log version of the Java run you can reference if the run hits programmatic issues and to cross-reference with your data input/output
- You will find run_synthea.py_[date].log in the project directory
  - This is our helper function logging. It provides some wrapper logging for the Java function, much of the same Java logging as above, and some timing statistics
  - This also provides some debugging opportunity for the formatting operations of our summary output.

#### Output files

- Running synthea will create the output folder in your project directory. This folder is where all patient records will be exported. Files will be exported to subfolders based on their type
- Specifically, you have the option to configure synthea (see "**Configurations**" below)
- Some description of the possible CSV summary outputs are documented here: [LINK](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary)

### Configurations

- Synthea runs with a multitude of optional settings, specified in a standalone text file in your project directory. We name this file "synthea_settings"
- Some description of this file and its use is documented here: [LINK](https://github.com/synthetichealth/synthea/wiki/Common-Configuration)
- The original default settings document from synthea org can be referenced here: [LINK](https://github.com/synthetichealth/synthea/blob/master/src/main/resources/synthea.properties)
