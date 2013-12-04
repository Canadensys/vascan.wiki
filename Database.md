All database access are managed by the [canadensys-data-access](https://github.com/Canadensys/canadensys-data-access) library and scripts are available [here](https://github.com/Canadensys/canadensys-data-access/tree/master/src/main/resources/script/vascan).
## Taxon
Taxa and synonyms are stored in the `taxon` table as nomials. Taxa and synonyms are differentiate by the `statusid`.
## Taxonomy
The taxonomy is managed by a parent/child association in the `taxonomy` table. A taxon can only have one parent.
### Synonym
Synonyms are also managed as a parent/child association in the `taxonomy` table but have a different status in the `taxon` table. It is possible to have more than one parent for the same synonym.
### Hybrid
Hybrid parents are stored as a parent/child association in the `taxonhybridparent` table. The hybrid (child) normally have 2 parents but in some circumstances, 1 parent or more than 2 parents can be found.

## Lookup table
The `lookup` table is updated when data are pushed to the public portal. This table is basically a dernomalized version of taxon and synonym data. The goal is to avoid some costly joins on multiple tables when reading the data for the public portal.
### Denormalization
In the denormalization process, the higher hierarchy is built for each accepted taxon. A calculated habit is also generated to represent the hierarchy. The scientific name is also built from the nomials.
### Nested sets
The `lookup` table also stores the [nested sets](http://www.evanpetersen.com/item/nested-sets.html) left/right values to allow fast query of tree sections.

