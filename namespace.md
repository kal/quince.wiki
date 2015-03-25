# Purpose

Manage namespace prefix declarations for the repository.

The namespaces prefixes will be managed in the options file for the quince repository. They are used for expanding CURIEs on the command line and for compacting full URIs when exporting RDF in formats that support it and/or when reporting URIs in quince command output.

# Features

add subcommand to add a namespace prefix
remove subcommand to remove a namespace prefix
list subcommand to list all namespace prefix declarations

It is an error to attempt to overwrite a prefix - it must be explicitly removed first.

# Examples

Declare a new prefix:

    quince namespace add foaf http://xmlns.com/foaf/0.1/

Remove a prefix declaration:

    quince namespace remove foaf

List prefix declarations:

    quince namespace list
