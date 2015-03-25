# quince import

## Purpose

Import data into the quince repository from a local file or remote (HTTP(S)) URL. 

## Features

  * Allow a default graph to be specified for converting triples to quads.
  * Support format detection by file extension (e.g. .nt = NTriples, .rdf=RDF/XML).
  * Support format detection by content-type header for HTTP requests.
  * Support reading gzip and/or bzip compressed file ?
  * Support format override as a command line.

## Examples
Import triples from a local file into the quince default graph:

	quince import my_file.nt
	
Import triples into a named graph:

	quince import -g http://example.org/mygraph my_file.rdf
	
Import from a remote URL

	quince import http://example.org/some/data/dump.nt
	
Import from a compressed data dump

	quince import datadump.nt.gz
	
