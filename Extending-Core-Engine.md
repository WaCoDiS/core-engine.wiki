### Integrate new DataEnvelopes and SubsetDefinitions

This section describes the code additions that have to be made so that WaCoDiS Core Engine (Module: _Wacodis Job Definition Evaluator_) can handle new [DataEnvelopes and SubsetDefinition](https://github.com/WaCoDiS/apis-and-workflows).

***

Preconditions:
1. Java classes must be generated for the new data types that have been added to the schema. This can be done by executing `mvn clean install -p download-generate-models` for the _Wacodis Core Engine Data Models_ module.
2. When integration new types of DataEnvelopes and SubsetDefinitions to the WaCoDiS System the [WaCoDiS Data Access component](https://github.com/WaCoDiS/data-access-api) must be changed as well. The [wiki of WaCoDiS Data Access](https://github.com/WaCoDiS/data-access-api/wiki/Extending-Data-Access#integrate-new-dataenvelopes-and-subsetdefinitions) explains the changes that have to be implemented.

***
toDo  
#### Aditional Resources
[WaCoDiS Data Access](https://github.com/WaCoDiS/data-access-api)
