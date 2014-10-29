# Mixer [v1.0]

**Note:** _This is a small tool that we used in our evaluation of the ontop system (v1.11). Currently, it is strictly ontop-oriented and therefore it is not applicable to other systems. As future work we plan to 1) transform it into a general tool able to run OBDA systems and automatically collect statistics, and 2) release the source code under the Apache Licence Version 2.0._ 

**Note Update:**
_The code for **mixer** has been [released](https://github.com/ontop/obda-mixer) under Apache Licence Version 2.0. The released mixer is substantially different from the *mixer.jar* provided in this project---and, therefore, the guide here does not apply to the new mixer, and more powerful as it both allows multi-client tests and provide a general semi-automatic framework for testing other systems different from -ontop-. We invite you to have a look at the [obda-mixer](https://github.com/ontop/obda-mixer) project. We remind that the old *mixer.jar* provided in this project is bound to use the old version 1.11 of ontop._

It performs the tests on the ONTOP system, and it collect execution statistics. 

## Setting up the Queries

Each query should be written in its own ".q" file. Files should be numbered from 01.q, progressively. Query files have to be placed under

~~~
npd-benchmark/mixer/src/main/resources/davide/Templates/
~~~

### Queries with Placeholders and the TemplatesConf Folder

Queries can contain placeholders ($) for values that should be picked from a chosen column in a table of the database. The following shows an example of query with placeholders:

~~~
PREFIX npdv: <http://sws.ifi.uio.no/vocab/npd-v2#>

SELECT *
WHERE {
  [ npdv:productionYear ?year ;
    npdv:productionMonth ?m ;
    npdv:producedGas ?g ;
    npdv:producedOil ?o
 ]
 FILTER (?year > $)
 FILTER(?m >= $ && ?m <= $ )
} 
~~~

The query contains three placeholders. You can tell the Mixer how to replace the each placeholder with a value through a configuration file placed in 

~~~
npd-benchmark/mixer/src/main/resources/davide/TemplatesConf/
~~~

The configuration file needs to have the same name as the query file. A configuration file for the query above looks like the following:

~~~
table_1 column_1
table_2 column_2
table_3 column_3
~~~

The Mixer proceeds as follows: the first occurrence of the placeholder in the query (namely, the occurrence of $ in line "FILTER (?year > $)") will be replaced with a value from column _column_1_ of table _table_1_; the second occurrence of the placeholder in the query will be replaced with a value from column _column_2_ of table _table_2_; the third occurrence of the placeholder in the query will be replaced with a value from column _column_3_ of table _table_3_.

## Test Folders
Results from each tests will be copied in a test folder placed in 

~~~
npd-benchmark/mixer
~~~

Each test folder has a number as name, and it must contain:

1. An owl file
2. An obda file
3. A file called "dbName" 

*dbName* must contain a single line with the name of the database specified in the obda file. 

Tests are run through the *tester.sh* script:

~~~
#!/bin/sh


# Specify here the tests that need to be performed as a number in the for cycle.
#
#
#

do_test () {
    for i in 1 2 3 4 5 6 7 8 # Test with parameters in folders 1 ... 8
    do
DBNAME=`cat $i/dbName` # Read the database name
echo $DBNAME
java -jar Mixer.jar $DBNAME 10 "$i/npd-v2-ql_a.owl" "$i/npd-v2-ql_a.obda" true > "$i/stdout.txt" # Run the mix 10 times, and put the results in $i/stdout.txt
# True stands for "Rewriting ON" (Tree-witness Rewriting)

# Put the executiion statistics in the $i folder.
cp src/main/resources/davide/stats.txt "$i/"
cp src/main/resources/davide/statsMixer.txt "$i"
    done
}

do_test
~~~

Results of each test (files *stats.txt* and *statsMixer.txt*) will be copied in the relative test folder. 