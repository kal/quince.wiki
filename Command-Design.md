# Command design

This is not a specification of how the code currently works! Rather it is an attempt to bring together thoughts
on how quince command should work - so its sort of a design / requirements spec for quince commands.

## Command List

* [[init]](CommandDesign.init) : initialise a quince repository
* [[import]](CommandDesign.import) : import RDF data into a quince repository
* [[export]](CommandDesign.export) : export RDF data from a quince repository
* [[assert]](CommandDesign.assert) : add a new fact (quad) to the repository
* [[retract]](CommandDesign.retract) : remove a fact (quad) from the repository
* [[diff]](CommandDesign.diff) : show the facts added to/removed from the repository
* [[namespace]](CommandDesign.namespace) : manage namespace prefix definitions
