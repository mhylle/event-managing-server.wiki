Welcome to the event-managing-server wiki!

This serves as the API for the event managing project.

The server consists of modules. In order for the modules to be usable through the API they have to be defined
in the database.

== Authorization Model ==
2 parts has to be in place in order for a module to be usable
# The code has to be there
# It has to be defined in the database

Ad 1. 
Base modules such as a user, group, event, location module have been provided by the system but they can be replaced in the administration ui, by specifying the location of the replacement module.