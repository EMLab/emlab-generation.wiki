## Query Files
The standard query file used for analysis lies in the emlab-generation subfolder and is named `queries.properties`, however other query files can be defined in the configuration scripts (`scriptConfigurations.cfg` and `rConfig.R`). In principle, two types of queries can be formulated (strictly speaking more, but the analysis scripts are only prepared for these two types): **Simple Queries** which have a single result per tick (time value), but which may nonetheless be composed by several values (e.g. the installed capacities of all technologies) and **Table Queries** which have multiple results per tick (e.g. a table with power plants in each line, and values of these power plants defined in the columns). The basic layout of the configuration file is as follows (the double quotes " are mandatory):

`"Query_Name1", "Query_Object1", "Query1",

"Query_Name2", "QueryObject2", "Query2",

`
