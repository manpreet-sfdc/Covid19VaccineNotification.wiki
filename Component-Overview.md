In this library, the naming conventions are camelCase for Lightning Web Components, Apex Class.
Below is a high level overview of the top level components in the repo:


| Component Name| Description   | Component Type|
| ------------- |:-------------:| -----:|
| [IndividualDataBatch.cls](https://github.com/manpreet-sfdc/Covid19VaccineNotification/blob/master/force-app/main/default/classes/IndividualDataBatch.cls)      |  Batch class which reads the .txt file(JSON Encoded) uploaded to static resource and inserts records in Individual__c Object| Batch Apex|
| [IndividualDataController.cls](https://github.com/manpreet-sfdc/Covid19VaccineNotification/blob/master/force-app/main/default/classes/IndividualDataController.cls)   | Apex controller that handles different methods such as loading individual record into datatable, sending notification and finding nearby vaccination center |Apex Class|
| [IndividualDataControllerTest.cls](https://github.com/manpreet-sfdc/Covid19VaccineNotification/blob/master/force-app/main/default/classes/IndividualDataControllerTest.cls)  | are neat      |    $1 |
| zebra stripes | are neat      |    $1 |
| zebra stripes | are neat      |    $1 |