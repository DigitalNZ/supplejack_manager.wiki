The harvester manager is a rails application that provides a visual interface into the harvesting and link checking processes within the harvester worker. The manager uses active resource to interface into the workers models using a restful interface. It allows the harvest operator to do the following:

* Create parsers.
* Run/view harvests.
* Schedule harvests.
* Preview a record before it is harvested.
* Define parser templates.
* Suppress a collection in the Supplejack API.
* View all suppressed collections in the Supplejack API.
* Define rules for checking links in the Supplejack API.
* View the statistics for the link checker. (which links were suppressed on a given day etc).  

* [[Parser DSL (Domain Specific Language)|Parser-DSL-(Domain-Specific-Language)]]
* [[Attribute-Transformation-Options|Attribute-Transformation-Options]]
* [[Enrichment|Enrichment]]
* [[Modifiers|Modifiers]]
* [[Snippets|Snippets]]
* [[Validations|Validations]]
* [[XML-Namespaces|XML-Namespaces]]