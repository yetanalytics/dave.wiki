Welcome to the Project DAVE contributing wiki page!

First off, thank you for stopping by. We appreciate your interest in the project and hope that this page will provide all the necessary information for getting started with contributing to the project.

# Background
DAVE is all about creating a link between learning questions, the algorithm which may answer them, and data visualizations which best display what the algorithms return. 

The current template is structured like this ([and is available here](https://github.com/yetanalytics/dave/tree/master/docs/algorithms)):

- Section Title: Learning Question
- Statement Requirements
- LRS query to get Input Statements
- Statement Parameters to Utilize
- Algorithm: Summary
- Algorithm: Formal Specification
- Algorithm: Pseudocode
- JSON schema for the Return Value of the Algorithm
- Visualization: Description
- Visualization: Prototype
- Prototype Improvements

This structure may change in future iterations of the project, but as of writing this page (9/5/2018), above is the current template.

# What Can I Work On? 
There is a list of existing learning questions [here](https://github.com/yetanalytics/dave/projects/1) but it is also possible to submit new learning questions, see below for more info. Within a learning question, you can work on any of the sections listed in the Background section. 

Future iterations of DAVE will include example implementations of the algorithms in various coding languages. You may submit algorithm implementations for existing learning questions but please do not submit a new algorithm implementation alone. Instead, submit a new learning question with the algorithm implementation; for more information, see Submitting New Learning Questions section below.

# Where Should I Work?
At the top level of the repo, there should be a directory for each learning question. If there isn't, you should make one named after the learning question. Within that directory, there should be these subdirectories
- implementation
- documentation
- visualization

## Implementation
Implementation is for algorithm implementations in various languages. Each implementation should contain a working, runnable algorithm and associated tests. 

## Documentation
Documentation is for material which describes the algorithm. Material should cover one or more of the template sections:
- Statement requirements
- LRS query to get input statements
- Statement Parameters to Utilize
- Algorithm summary
- Algorithm formal specification
- Algorithm pseudocode
- JSON schema for the return value of the algorithm

The material does not have to be written in Latex, any text format will do. 

## Visualization
Visualization is for material which relates to the visualization of the algorithms output. Things in this directory may include mockups, improvement suggestions, etc.

# Submitting New Learning Questions
To submit a new learning question, open a new issue where the title is the name of the learning question. Please include a description of the learning question, a rationale, and any other information you feel is relevant.

# Workflow
1) pick an existing learning question or create an issue for a new one
2) search for an existing branch for the learning question or make a new branch
3) find or create the top level algorithm directory and subdirectories (implementation, documentation and visualization)
4) commit/save your work to the appropriate subdirectory
5) when a learning algorithm is complete, submit the branch for a PR 

When the review process is complete, the content will be merged into the master document.
