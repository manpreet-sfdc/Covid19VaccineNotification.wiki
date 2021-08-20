In this library, the naming conventions are camelCase for Lightning Web Components, Apex Class.
Below is a high level overview of the top level components in the repo:


| Component Name| Description   | Component Type|
| ------------- |:-------------:| -----:|
| [IndividualDataBatch.cls](https://github.com/manpreet-sfdc/Covid19VaccineNotification/blob/master/force-app/main/default/classes/IndividualDataBatch.cls)      |  Batch class which reads the .txt file(JSON Encoded) uploaded to static resource and inserts records in Individual__c Object| Batch Apex|
| [IndividualDataController.cls](https://github.com/manpreet-sfdc/Covid19VaccineNotification/blob/master/force-app/main/default/classes/IndividualDataController.cls)   | Apex controller that handles different methods such as loading individual record into datatable, sending notification and finding nearby vaccination center. |Apex Class|
| [IndividualDataControllerTest.cls](https://github.com/manpreet-sfdc/Covid19VaccineNotification/blob/master/force-app/main/default/classes/IndividualDataControllerTest.cls)  | Test Class for IndividualDataController that verifies the methods are working as expected.| Apex Class |
| [showIndividualDataTable.html](https://github.com/manpreet-sfdc/Covid19VaccineNotification/blob/master/force-app/main/default/lwc/showIndividualDataTable/showIndividualDataTable.html)| Template file which holds data and displays dataTable     | HTMl File |
|[showIndividualDataTable.js] (https://github.com/manpreet-sfdc/Covid19VaccineNotification/blob/master/force-app/main/default/lwc/showIndividualDataTable/showIndividualDataTable.js) |  Javascript Controller which handles different events and in turn intracts with Apex Class | Javascript File |
|[showIndividualDataTable.js-meta.xml](https://github.com/manpreet-sfdc/Covid19VaccineNotification/blob/master/force-app/main/default/lwc/showIndividualDataTable/showIndividualDataTable.js-meta.xml)| Meta file which holds the API version as well as the targets where this components can be available |  XML File |