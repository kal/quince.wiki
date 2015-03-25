# Purpose

Add a statement to the quince repository.

# Features

Allow a default target graph to be optionally specified on the command line
Allow Turtle-style separators to assert multiple statements in a single command.
Allow CURIEs to be used rather than full IRIs
Use Turtle quoting rules.
Allow "a" as a shortcut for rdf:type.

# Examples

A simple assert into the default graph:

    quince assert <http://example.org/person/alice> <http://xmlns.com/foaf/0.1/name> "Alice"

Assert a statement in a named graph

    quince assert --graph http://example.org/my_graph <http://example.org/person/alice> <http://xmlns.com/foaf/0.1/name> "Alice"

Assert using CURIEs:

    quince assert --graph g:my_graph p:alice foaf:name "Alice"

Assert multiple statements:

    quince assert --graph g:my_graph p:alice foaf:name "Alice"; foaf:mbox "alice@example.org"; a foaf:Person
