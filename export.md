# Purpose

Export data from one or more graphs in a quince repository to a local RDF file.

# Features

* Auto-detect format based on output file name.
* Allow merge of graphs when the output format is a graph format such as n-triples.
* Allow override of detected format
* Allow one or more graph URIs to be specified as a filter. 
* Allow one or more resource URIs to be specified as a filter
* Allow use of full IRIs or CURIEs for filter terms

# Examples

Export all graphs to an NQuads file:

    quince export export.nq

Export a named graph:

    quince export --graph http://example.org/my_graph export.nt

Export multiple named graphs:

    quince export --graph http://example.org/my_graph --graph http://example.org/another_graph export.nt

Override output format:

    quince export --format trix export.xml

Export all statements about a single resource:

    quince export --subject http://example.org/id/resource export.nt

Export statements about multiple resources:

    quince export --subject http://example.org/id/foo--subject http://example.org/id/bar export.nt

Use CURIEs for more compact command lines:

    quince namespace add eg http://example.org/id/
    quince export --subject eg:foo export.nt
