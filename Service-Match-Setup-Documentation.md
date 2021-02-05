The following Wiki page will walk new Service Match users through important steps to configure and customize their Service Match. It will also review data that needs to exist in order to see results in Service Match.

# Configuration
## UI Setup
To use the custom Lightning component, activate myDomain in your Salesforce org. For more information, see Set Up My Domain.

The ReferralRecommendations page contains the Lightning component. Or you can add the component to a Contact page that you use in other apps.

1. In Lightning App Builder, open your contact page. Drag the custom component to the page.
2. Drag a flow component to the page and set it to the Client Profile Builder flow, and then use the checkbox to pass in the contactID as the recordId for the flow.
3. Add the Birthdate field to the Contact Page Layout if you haven’t already.

## Message Setup
### Configuring an Email Service for the Client Recommendations Inbound Email Handler
### Create the Email Service
From Setup, enter Email Services in the Quick Find box. Select Email Services and select **New Email Service**. 

1. Enter a name in the Email Service Name field. The example uses Client Referral Email Service.
2. In the Apex Class field, type RecommendationsInboundEmailHandler.
3. Check the Activate box.
4. Select **Save and New Email Address**.

![](https://raw.githubusercontent.com/Salesforce-org-Impact-Labs/01HousingandHomelessness/f2b468ebdbab7af8014edfb96ab8c299f129a42e/docs/images/New_Email_Service.png)

### Create a New Email Address
1. In Email Address Name and Email Address you can enter the name of your choice. 
2. Check the Active box to activate the email address. 
3. In the Context User field, select a user that has System Administrator privileges. This user will be the owner of any record created by the inbound email handler.
_Note: Create a special context user so that it doesn’t become inactive._
4. Select **Save**.

![](https://raw.githubusercontent.com/Salesforce-org-Impact-Labs/01HousingandHomelessness/e26879b1ed4e5eac1ea75f8a7470171f25b3c998/docs/images/New_Email_Address.png)

5. In the Email Addresses section, copy the email address you just created. It will be a very long email address that begins with the Email Service Name you used. You'll be using this email address in the next section so you will want to paste it somewhere so you can easily access it.

![](https://raw.githubusercontent.com/Salesforce-org-Impact-Labs/01HousingandHomelessness/549b88e7011090585790152d3efcf8c5b7296899/docs/images/Complete_Email_Service.png)

### Create Your Organization-Wide Email Address
After you create the Email Address, make it an Organization-Wide Email so that you can use this email address as the Reply-To email in messages to your clients. Match the name to your organization.

1. From Setup, enter Organization-Wide Addresses in the Quick Find box. In the Organization-Wide Email Addresses section, select **Add**.
2. Enter a Display Name to appear as the Sender for system-sent emails. This is what will appear when someone receives an email from you so you may want to include something specific to your organization.
3. In the Email Address field, paste the email address you copied from the last step. 
4. Select the profiles that you want to use this address. Make sure to include the Context User profile.
4. Select **Save**.

![](https://raw.githubusercontent.com/Salesforce-org-Impact-Labs/01HousingandHomelessness/0afb930a541025b8ed67dec8d827c510a355034c/docs/images/Create_Org_Wide_Email.png)

### Confirm the Organization-Wide Email Address
To activate the Organization-Wide email, first validate the email address.

![](https://raw.githubusercontent.com/Salesforce-org-Impact-Labs/01HousingandHomelessness/3038a4fad16030a64ade1afff849dbd93c0f26c8/docs/images/Validate_Email_Address.png)

When the Email Service handler code receives a request to validate the email address, it creates a Task. This Task is assigned to the Context User that you specified when you created the Email Address.

1. Log in as the Context User and navigate to the Home tab, where you can view the Tasks assigned to this user.
2. For Lightning users, ensure that the Task List is set to show My Tasks.

![](https://raw.githubusercontent.com/Salesforce-org-Impact-Labs/01HousingandHomelessness/b736c43294d4bded9cb69dd4f347da3f04506a09/docs/images/Confirm_Address_Task.png)

3. To open the special Task, click **Confirm Organization-Wide Email Address**.

![](https://raw.githubusercontent.com/Salesforce-org-Impact-Labs/01HousingandHomelessness/29e4326b8c7a0af7460c32b12c69065b1161b7e6/docs/images/My_Tasks.png)

4. The task Comments contain the text of the verification email and a link to confirm the Organization-Wide Email Address. Click the link or copy and paste it into a browser to confirm the address.

![](https://raw.githubusercontent.com/Salesforce-org-Impact-Labs/01HousingandHomelessness/37a1434f10e3ace13d2b82e7e4c328f6d5c22ae4/docs/images/Confirm_Address_Task.png)

After you click the link or enter it into a browser, you see a message that the email is verified.

![](https://raw.githubusercontent.com/Salesforce-org-Impact-Labs/01HousingandHomelessness/48bb79badf73359649ef86a1101fe5bd176e50d2/docs/images/Confirm_Message.png)

### Configure the Email in the Custom Metadata Type Record
From Setup, enter Custom Metadata Types in the Quick Find box. Click the Manage Records link for the Referral Recommendations. 

![](https://raw.githubusercontent.com/Salesforce-org-Impact-Labs/01HousingandHomelessness/282de7c81db1fde98e14fda74481067db3501d7f/docs/images/Custom_Metadata_Type.png)

1. Edit the Organization Default record, then enter the email service’s email address into the Recommendations Email Service Address field. 
2. Select **Save**.

![](https://raw.githubusercontent.com/Salesforce-org-Impact-Labs/01HousingandHomelessness/282de7c81db1fde98e14fda74481067db3501d7f/docs/images/Referral_Recommendations_Setting.png)

### Schedule Batch Jobs
To send referrals and referral follow up messages to clients, schedule two batch jobs.

* Batch_SendInitialClientReferrals
* Batch_SendReferralFollowupReminders

To schedule the batch classes to execute at least once daily, see Salesforce Help,[Schedule Apex Jobs](https://help.salesforce.com/articleView?id=code_schedule_batch_apex.htm&type=5).

Suggested names for the jobs are:

* Initial Referral
* Referral Followup

You can schedule batch classes or you can run them at any time using the Execute Anonymous function in Salesforce. See Salesforce Help for more information: [Executing Anonymous Apex Code](https://help.salesforce.com/articleView?id=code_dev_console_execute_anonymous.htm&type=5)

To execute the initial referral batch job, execute the following code snippet: refrec.Batch_SendInitialClientReferrals batchable = new refrec.Batch_SendInitialClientReferrals(); Database.executeBatch(batchable);

To execute the referral followup batch job, execute the following code snippet: refrec.Batch_SendReferralFollowupReminders batchable = new refrec.Batch_SendReferralFollowupReminders(); Database.executeBatch(batchable);

# Data Setup
You will need Referral Programs in order to see results in Service Match. To import provider and service records, you can use an aggregator account with a supported aggregator or you can create records manually.

***


### Custom Metadata
From Setup, search for Custom Metadata Types in the Quick Find box. 
1. Select Manage Records on **Referral Recommendations Setting**.
2. Edit the Organizational Defaults and set your default latitude/longitude , your maximum distance, and email address.

To use a tool to find coordinates for your default address, see: [Latitude and Longitude Finder on Map Get Coordinates](https://www.latlong.net/).

***


### Account
Create one or more accounts to represent providers.

***


### Services
From the Referral Programs(refrec__Service__c object) tab, add one or more Services that the Provider provides and fill out all the information. 
1. Select **New** to create a new Referral Program.
2. Enter the service name in the Name field. If this program is related to a specific provider, you can add that in the Provider field.
3. Select the program type in the Type dropdown.
4. In the All Types area, move over the type or types to the chosen section. 
5. Under the Location section, add the Latitude and Longitude for the program. To use a tool to find the coordinates for your program location, see: [Latitude and Longitude Finder on Map Get Coordinates](https://www.latlong.net/).
6. Under the Housing and Employment sections, check off any areas that are relevant for that particular program.
7. Select **Save**
8. If the program has specific operating hours, you can add those on the Related tab once the program has been created and saved

***


### Contact
Create a contact to represent someone you want to create a referral for. Their geolocation (uses the Other Address field by default) and age needs to match the service to be able to see it.