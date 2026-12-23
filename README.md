# GaDB

Git as DataBase (GaDB) is a project that uses git storage system
as a database based on JSON arrays as files. The main objective
of this project is create a public database of raw and
static information that anyone can dowload for their
projects and also that anyone will be allowed to edited
(and try to merge it with the main repo or keep the changes
only for themself).

## Quick start

After install the CLI and set the configuration of
the database via the *gadb.config.json* file, you can
try to execute the following command:

```bash
gadb init
```

This command will create the *gadb* folder, wheres the 
database is storaged splitted by files according of
how the repository had been configurate this system.
Also create the folder *gadb-local* that allow
apply the changes in a sandbox. (also this file create or
edit *.gitignore* file if it exists)

## Workflow

The way that you can edtit the data is via commits,
basically, every commit is a change but of only one
register can be edited per commit using different actions
that interact with it, theses are the actions that you
can do:

- **ADD**
- **EDIT**
- **DELETE**

To interact with one action is using the folder (this
system create it using its CLI) *gadb-local* (that git may
ignore) that create a tree files inside of every action
using this form: *ACTION.json*, theses files contain
properties to apply that specific action in a sandbox.

Also every action isn't added direclty to the JSON
file, it's added to a subfolder in the *gadb* folder
(there is where the database is going to be storaged),
that subfolder is called *pending*, the name of files
inside it are hashes, the reason of that it's because that
folder is mainly designed that avoid merge conflicts
on the remote reposetory that manteiners with one commans
apply the changes on the real files.
