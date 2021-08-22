After cloning the git repository ,Following setup has to be done in Salesforce--

1.  Login to Salesforce, Go to setup and search static resource

    a. Upload the file to the newly created static resource (in this [people.txt](https://github.com/manpreet-sfdc/Covid19VaccineNotification/blob/master/force-app/main/default/staticresources/People.txt)) and mark cache control as public.

    b. Update the custom label Named - [Covid19Data](https://github.com/manpreet-sfdc/Covid19VaccineNotification/blob/master/force-app/main/default/labels/CustomLabels.labels-meta.xml) with the name of static resource.

2.  In order to load the individual's data in Individual__c object, we  need schedule the batch class as per the frequency(daily, weekly or monthly). 
      We can either run it from developer console with below command or can write scheduler class. Also, vaccination center data is stored under    
      Vaccination_Center__c object.
    `IndividualDataBatch batch=  new IndividualDataBatch();`

     `Database.executebatch(batch);`

3.  Upon the data load, create a tab for the newly created LWC component.
	  a. Search for tabs in setup , click new tab under Lightning Components.
	  b. Click on New, fill in the details and select the component named 'showIndividualDataTable'.
	  c. Also if needed we can create separate app as well and add above created tab over there. For this go to setup and search App Manager and click on New Lightning App and fill in the details and click Save. 
	  d. Under Navigation Items, add the above created tab in step 3b and click save.

4. After the successful creation of the app or tab ,go to app launcher and search for the newly created app or tab. The data table will looks as below
   which has individual's data shown with the higher age at the top. 

    ![dataTable](https://github.com/manpreet-sfdc/Covid19VaccineNotification/blob/master/force-app/manifest/screenshots/dataTable.JPG)

5. Data Table has four Row Actions as - 
		Refer to the screenshot below- 
		![dataTable -RowActions](https://github.com/manpreet-sfdc/Covid19VaccineNotification/blob/master/force-app/manifest/screenshots/dataTable-Rowactions.png)

	 a. View - This action redirects to record detail page in a subtab and user can view the record details. It's a standard action.
	 
	 b. Edit -  This action helps in editing the record. It opens up the modal window as record details page. It's a standard action.
	 
	 c. Find Vaccination Center -  This action finds up the nearest vaccination center for the individual based upon the logic written in apex and 
		populates the Nearest vaccine center column for the individual dynamically and notifies the user with toast message. Refer to the screenshot below
		![Nearest-VaccinationCenter](https://github.com/manpreet-sfdc/Covid19VaccineNotification/blob/master/force-app/manifest/screenshots/datatable-Vaccination%20centerActions.png)
    
  d. Send Notification -  This action sends email notification to the individual. It marks the notification sent columns as true when the email is sent 
     as well as the user is notified with Toast Message. For this action, the email must be populated over Individual's record. Refer to the screenshot 
     below for reference - 
    ![dataTable-Send-Notifcation](https://github.com/manpreet-sfdc/Covid19VaccineNotification/blob/master/force-app/manifest/screenshots/datatable-SendNotificaiton-Actions.png)
6.   This automates the process builder and trigger an email and it captures the nearest vaccination center over the email template. Refer to the 
      screenshot below-
      ![Email Notification](https://github.com/manpreet-sfdc/Covid19VaccineNotification/blob/master/force-app/manifest/screenshots/Email-Template.JPG)