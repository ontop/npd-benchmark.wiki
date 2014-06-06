# Mixer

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

The Mixer proceeds as follows: the first occurrence of the placeholder in the query (namely, the occurrence in line "FILTER (?year > $)") will be replaced with a value from column _column_1_ of table _table_1_; the second occurrence of the placeholder in the query will be replaced with a value from column _column_2_ of table _table_2_; the third occurrence of the placeholder in the query will be replaced with a value from column _column_3_ of table _table_3_.