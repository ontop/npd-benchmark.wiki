The NPD benchmark(v1.1) is a benchmark specifically designed for OBDA systems. An OBDA system is a system that separates the user from the physical data source(s) by means of a conceptual view of the data which provides the user with a convenient vocabulary.

The benchmark provides the following components:

1. MySQL and PostegreSQL dumps for the original NPD dataset
2. [21 Real World Queries [v1.1]](Queries [v1.1])
3. [Ontology](Ontology)
4. [Mappings](Mappings) files, for PostgreSQL (only v1.1) and MySQL
5. The [Data Generator [v1.1]](https://github.com/ontop/vig)
6. An extensible automatized testing platform, [Mixer [v1.1]](https://github.com/ontop/obda-mixer), that can be adapted in order to work with any OBDA system providing a Java OWL API

### Experimental

* [SWRL-NPD](SWRL-NPD) An enriched version of the NPD ontology with SWRL axioms. 

### Development and Future Directions

Check the [Development](Development) page.