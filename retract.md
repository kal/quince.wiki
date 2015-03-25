# Purpose

Remove one or more statements from a repository

# Features

Support wildcard matching on parts of the statement.
Support use of CURIEs in place of full IRIS for more compact command line.
Allow use of turtle style quoting of IRIs for consistency with the assert, but don't require it.
Allow use of --graph for consistency with assert, but also allow a fourth position in the pattern.

# Examples

Retract all statements about a single resource:

    quince retract http://example.org/foo

Retract all properties of a given type on a single resource

    quince retract <http://example.org/foo> foaf:name

Retract all properties of a given type on from all resources

    quince retract * foaf:name

Retract all statements that some resource has a foaf:name "Bob"

    quince retract * foaf:name "Bob"

Retract all statements from a named graph

    quince retract * * * http://example.org/my_graph

or

    quince retract --graph http://example.org/my_graph *

Note that in the latter form the predicate and object parameters default to a wildcard anyway so there is no need to explicitly specify * * *

# Implementation Note

Due to the subject-oriented nature of the quince repository, retract commands that have a wildcard in the subject will require a full scan of the repository and so will definitely be slow...