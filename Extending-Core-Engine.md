### Integrate new DataEnvelopes and SubsetDefinitions

This section describes the code additions that have to be made so that WaCoDiS Core Engine (Module: _Wacodis Job Definition Evaluator_) can handle new [DataEnvelopes and SubsetDefinition](https://github.com/WaCoDiS/apis-and-workflows).

***

Preconditions:
1. Java classes must be generated for the new data types that have been added to the schema. This can be done by executing `mvn clean install -p download-generate-models` for the _Wacodis Core Engine Data Models_ module.
2. When integration new types of DataEnvelopes and SubsetDefinitions to the WaCoDiS System the [WaCoDiS Data Access component](https://github.com/WaCoDiS/data-access-api) must be changed as well. The [wiki of WaCoDiS Data Access](https://github.com/WaCoDiS/data-access-api/wiki/Extending-Data-Access#integrate-new-dataenvelopes-and-subsetdefinitions) lists the changes that have to be implemented.

***
1. extend _matchAttributes_ in class [BasicDataEnvelopeMatcher](https://github.com/WaCoDiS/core-engine/blob/master/job-definition-evaluator/src/main/java/de/wacodis/coreengine/evaluator/wacodisjobevaluation/BasicDataEnvelopeMatcher.java):  
The method _matchAttributes_ must return true if a DataEnvelope (available data set) matches a SubsetDefintion (input description). For that the switch statement should be extended. This method only matches technical attributes (e.g. layerName or cloudCoverage), matching of extent and time frame must not be included in this method. Implementation for other data types can serve as reference (see for example method _matchCopernicusDataEnvelope_) 
2. extend _matchSourcesTypes_ in class [BasicDataEnvelopeMatcher](https://github.com/WaCoDiS/core-engine/blob/master/job-definition-evaluator/src/main/java/de/wacodis/coreengine/evaluator/wacodisjobevaluation/BasicDataEnvelopeMatcher.java):  
The method _matchSourcesTypes_ must return true if the source type (attribute) of a DataEnvelope matches the source type of a SubsetDefinition (e.g _SensorWebDataEnvelope_ and _SensorWebSubsetDefinition_). For that the If-Else block should be edited.

#### Aditional Resources
[WaCoDiS Data Access](https://github.com/WaCoDiS/data-access-api)
