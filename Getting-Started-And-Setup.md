After cloning the git repository ,Following setup has to be done in Salesforce--

1.Login to Salesforce, Go to setup and search static resource
  a. Create static resource, upload the file(in this [people.txt](https://github.com/manpreet-sfdc/Covid19VaccineNotification/blob/master/force-app/main/default/staticresources/People.txt)) and mark cache control as public.
  b. Update the custom label Named - [Covid19Data](https://github.com/manpreet-sfdc/Covid19VaccineNotification/blob/master/force-app/main/default/labels/CustomLabels.labels-meta.xml) with the name of static resource.

2. In order to load the individual's data in Individual__c object, we  need schedule the batch class as per the frequency(daily, weekly or monthly). We can either run it from developer console with below command or can write scheduler class.

`IndividualDataBatch batch=  new IndividualDataBatch();`

`database.executebatch(batch);`

3. Upon the data load, create a tab for the newly created LWC component.
  a. Search for tabs in setup , click new tab under Lightning Components.
  b. Click on New, fill in the details and select the component named 'showIndividualDataTable'.
  c. Also if needed we can create separate app as well and add above created tab over there. For this go to setup and search App Manager and click on 
     New Lightning App and fill in the details. 
  d. Under Navigation Items, add the above created tab in step 3b.

4. After the successful creation of the app or tab ,go to app launcher and search for the newly created app or tab. The data table will look somewhat like this.
![dataTable](https://github.com/manpreet-sfdc/Covid19VaccineNotification/blob/master/force-app/manifest/screenshots/dataTable.JPG)