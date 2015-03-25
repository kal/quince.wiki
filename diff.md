# Purpose

Report on diffs between commits or between commits and the working tree. The principle differences between quince diff and git diff are:

1. quince diff will report only on differences in the quince repository. git diff will also report on files that are in the git repo but outside the quince repo.
1. quince diff's output will be resource oriented, grouping diffs by their subject rather than by the source file.
1. quince diff can optionally generate the diffs as a SPARQL UPDATE transaction

# Features

* Diff staging area with a commit (defaulting to head) -- this would be the default comparison
* Diff two commits using Git commit reference syntax
* Restrict the diff to statements about a particular subject
* Restrict the diff to statements from a particular named graph

# Examples

Show all uncommitted changes: 

    quince diff

Show all changes made relative to the commit before last:

    quince diff HEAD^

Show changes between the latest commit and the preceding one:

    quince diff HEAD HEAD^

Filter to only a subject
    
    quince diff --subject eg:foo

Filter to show only changes in a specific graph 

    quince diff --graph g:example_graph