### Integrate new DataEnvelopes and SubsetDefinitions

This section describes the code additions that have to be made so that WaCoDiS Core Engine (Module: _Wacodis Job Definition Evaluator_) can handle new [DataEnvelopes and SubsetDefinition](https://github.com/WaCoDiS/apis-and-workflows).

***

Preconditions:
1. Java classes must be generated for the new data types that have been added to the schema. This can be done by executing `mvn clean install -p download-generate-models` for the _Wacodis Core Engine Data Models_ module.
2. When integration new types of DataEnvelopes and SubsetDefinitions to the WaCoDiS System the [WaCoDiS Data Access component](https://github.com/WaCoDiS/data-access-api) must be changed as well. The [wiki of WaCoDiS Data Access](https://github.com/WaCoDiS/data-access-api/wiki/Extending-Data-Access#integrate-new-dataenvelopes-and-subsetdefinitions) lists the changes that have to be implemented.

***
1. extend _matchSourceTypes_ in class [SourceTypeDataEnvelopeMatcher](https://github.com/WaCoDiS/core-engine/blob/master/job-definition-evaluator/src/main/java/de/wacodis/coreengine/evaluator/wacodisjobevaluation/SourceTypeDataEnvelopeMatcher.java):  
The core engine (Evaluator) only checks if a DataEnvelope is a potential match (candidate) for a job input. Exact matching is done by sending a request do Data Access API. The method _matchSourceTypes_ must return true if a DataEnvelope's source type (available data set) matches the source type of a SubsetDefinition (input description). For that the conditional branch should be extended. This method should only matche source types and no technical attributes (since this is done by requesting Data Access API. 


#### Aditional Resources
[WaCoDiS Data Access](https://github.com/WaCoDiS/data-access-api)
