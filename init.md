# init

## Purpose

Initialise a quince repository.

The quince repository directory is named .quince and is created as a top-level subdirectory of the git repository (i.e. in the same directory that holds the .git directory). The init procedure will create this directory, add an initial options file and update (or create) a local .gitignore to ignore any purely local quince repository files. If quince eventually also uses git hooks, this would be a good place to set up those hooks.

A git repository can only contain one quince repository.

This command can only be run from inside a directory that is the top level of a git repository or in a sub-directory of a git repository (but the quince repository is always created at the top level of the git repository).

## Example

    quince init