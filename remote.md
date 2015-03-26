# Purpose

Manage the set of remote SPARQL endpoints that the quince repository can be pushed to.

NOTE: This is all about tracking SPARQL endpoints that we can quince [[push]] data to. To track other quince repositories, use `git remote`.

# Examples

Add a new SPARQL remote named my_sparql:

    quince remote add my_sparql http://server.com/my/sparql/update/endpoint

Remote the SPARQL remote named my_sparql:

    quince remote remove my_sparql
