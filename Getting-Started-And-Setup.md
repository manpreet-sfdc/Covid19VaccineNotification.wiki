After cloning the git repository ,Following setup has to be done in Salesforce--

1.Login to Salesforce, Go to setup and search static resource
  a. Create static resource, upload the file(in this [people.txt](https://github.com/manpreet-sfdc/Covid19VaccineNotification/blob/master/force-app/main/default/staticresources/People.txt)) and mark cache control as public.
  b. Update the custom label Named - [Covid19Data](https://github.com/manpreet-sfdc/Covid19VaccineNotification/blob/master/force-app/main/default/labels/CustomLabels.labels-meta.xml) with the name of static resource.

2. In order to load the individual's data in Individual__c object, we  need schedule the batch class as per the frequency(daily, weekly or monthly). We can either run it from developer console with below command or can write scheduler class.

`IndividualDataBatch batch=  new IndividualDataBatch();`

***
`database.executebatch(batch);`