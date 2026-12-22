# GaDB

Git as DataBase (GaDB) is a project that uses git storage system
as a database based on JSON arrays as files. The main objective
of this project it's create a public database of raw and
static information that anyone can dowload for their
projects and also that anyone will be allowed to edited
(and try to merge it with the main repo or keep the changes
only for themself).

## Workflow

The way that you as an editor of data it's via commits,
basically, every commit it's a change but of only one
register can be edited per commit using different actions
that interact with it, theses are the actions that you
can do:

- **ADD**
- **EDIT**
- **DELETE**

To interact with one action is using the folder (this
system create it using its CLI) *gadb-local* that create
a tree files inside of every action using this form:
*ACTION.json*, theses files contain properties to
apply that specific action.
