# The Data Generator [v1.0]

The data generator creates synthetic tuples starting from an initial **source** database. The data produced by the generator will be added to a **target** copy of the initial database. Both source and target need to be specified as input of the generator, and they need to be **different** databases with **equal content** (i.e., same schema and same data).

The generator is, at the moment, _mysql_ specific. The current version does not support all _mysql_ datatypes. For a list of the supported datatypes please refer to [Supported Datatypes](datatypes).

The generator is released under the Apache License, Version 2.0; the source code, as well as the latest version of the generator, is available at https://github.com/ontop/vig (branch master). 

## The configuration file

The following piece of code reports a template of configuration file (_configuration.conf_)

~~~~~~~~~
JdbcConnector jdbc:mysql             # The only connector supported, at the moment
DbUrlOriginal addr:port/sourceDbName # The address, port, and name of the source database
DbUsernameOriginal userSrc           # The username for the access to the source database
DbPasswordOriginal pwdSrc            # The password for the access to the source database
DbUrlToPump addr:port/targetDbName   # The address, port, and name of the target database
DbUsernameToPump userTgt             # The username for the access to the target database
DbPasswordToPump pwdTgt              # The password for the access to the target database
randomGen false                      # If true, then the generator will behave as a pure random generator
obdaFile resources/npd-v2-ql_a.obda  # The location of the mapping file. 
pumperType DB                        # At the moment, DB is the only value available for this option
~~~~~~~~~

Please, use ***exactly one*** whitespace (" ") as separator between labels and values. 

## How to run

After setting up the configuration file, the following steps need to be performed.

### 1: Create the source and the target databases

First, make sure that you have correctly set up a source and an initial database. In order to obtain a source/target database starting from a dump file of the NPD database, one can use the following commands:

~~~~~~~~~~~~~
$ mysql --user="username" --host="address" --password="password" npdSource < npd-data-dump.sql
$ mysql --user="username" --host="address" --password="password" npdTarget < npd-data-dump.sql
~~~~~~~~~~~~~

Please observe that, before running the aforementioned commands, both the ***npdSource*** and the ***npdTarget*** databases need to be created through a mysql create. 

**Note:** The dump for the npd database can be found at [NPD FactPages](http://sws.ifi.uio.no/project/npd-v2/#data). The existence of a broken dump file has been reported. In case of problems, please try out this tested version of the [dump](https://github.com/ontop/npd-benchmark/tree/master/resources) file.

### 2: Execute the JAR
The command for running the generator is the following:

~~~~~
$ java -jar Generator.jar -f size
~~~~~

where ***size*** is a float representing the _desired increment_ for the *target* database. The desired increment is used to calculate the number of rows that need to be generated for each table in the database. For example, if a table in the target database has _n_ rows, and the desired increment is _2_, then the generator will insert _n*2_ rows in that table.