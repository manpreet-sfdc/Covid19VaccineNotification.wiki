In this implementation, Below is a high level overview of the top level metadata in the repo:
 |Metadata | Description| Metadata Type|
| ------------- |:-------------:| -----:|
| [Individual__c](https://github.com/manpreet-sfdc/Covid19VaccineNotification/blob/master/force-app/main/default/objects/Individual__c/Individual__c.object-meta.xml) | Object which holds individual data in salesforce| Object |
| [Vaccination_Center__c](https://github.com/manpreet-sfdc/Covid19VaccineNotification/blob/master/force-app/main/default/objects/Vaccination_Center__c/Vaccination_Center__c.object-meta.xml)   | Object which holds Vaccination Center data in salesforce |Object|


Below are the fields implemented in above two objects-


 |Field| Description| Field Type| Object  |
| ------------- |:-------------:| -----:|  -----:|
|Name  | Field which holds Name value of Individual|Text |Individual__c|
|Age__c| Field which holds Age value of Individual|Number|Individual__c|
|Geo__c| Field which holds Geolocation value of Individual|Geolocation|Individual__c|
|Email__c| Field which holds Email value of Individual|Email|Individual__c|
|Is_Notification_Sent__c| Field which holds whether Email notification has been sent to Individual|Checkbox|Individual__c|
|Nearest_Vaccination_Center__c| Field which holds the nearest vaccination center for individual|Checkbox|Individual__c|


 |Field| Description| Field Type| Object  |
| ------------- |:-------------:| -----:|  -----:|
|Name  | Field which holds Name value of Vaccination Center |Text |Vaccination_Center__c|
|Geo__c| Field which holds Geolocation value of Vaccination Center |Geolocation|Vaccination_Center__c|



