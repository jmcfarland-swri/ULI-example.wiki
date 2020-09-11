This document outlines the guide for contributing to the PARA-ATM Research Collection.  This repository is intended to showcase a collection of examples, demonstrations, and use cases for the national airspace safety and prognostics.

## Organization

The Research Collection is organized using a directory structure that groups "modules" by topic area.  At the top-level, there are directories associated with several general topic areas such as `human-performance` and `safety-risk-uq`.  Each topic directory is intended to hold a collection of related "modules", where each module showcases a particular analysis within that topic area.  Individual modules may contain code examples, related data, and Jupyter notebooks for interactive demonstration.

## Steps for Contributing

The basic steps for submitting a contribution to the Research Collection are as follows:
1.  Identify which of the main directories your contribution falls under.  In some cases, there may be overlap (a contribution may be related to multiple topics), but we suggest simply choosing the topic that is the most representative.  Modules can always be moved later if needed.
2.  Next, choose a name for your module.  This will be the name of the sub-directory that you create under the topic directory.  The module name should be short and descriptive if possible.  Refer to some of the examples, such as `vcas`, `svm-text-classifier`, etc.  As a convention, prefer to use dashes instead of underscores in the module name.
3.  Prepare the files that you would like to submit, and place them into the appropriately named directory on your computer.  More discussion of the types of files and content to submit is given below.
4.  Commit the files directly to the master branch.  This can be done a couple of different ways:
    - Using your web browser, got to the main project page and navigate into the topic directory where your contribution should go.  Then drag-and-drop your directory from your computer onto the webpage.  Write a short commit message about what you are adding, and you are done.  Make sure that before you drag-and-drop, your directory includes only those files that you want to submit.
    - Alternatively, you can use the Git command line client.  This is recommended if you intend to keep a local copy of the Research Collection on your computer that is synchronized with the version on GitHub.  You will need to first clone the repository to your computer and then use the Git command line client to "add" your files, "commit" them, and finally "push" them to the remote GitHub repository.  Unlike when working with the `paraatm` Python package, it is not necessary to use pull requests, and you can submit directly to the master branch.