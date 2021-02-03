The following Wiki page will instruct new Service Match users through important steps to setup and customize their Service Match. 

# Setup
### UI Setup
To use the custom Lightning component, activate myDomain in your Salesforce org.. For more information, see Set Up My Domain.

The ReferralRecommendations page contains the Lightning component. Or you can add the component to a Contact page that you use in other apps.

1. In Lightning App Builder, open your contact page. Drag the custom component to the page.
2. Drag a flow component to the page and set it to the Client Profile Builder flow, and then use the checkbox to pass in the contactID as the recordId for the flow.
3. Add the Birthdate field to the Contact Page Layout if you haven’t already.

## Message Setup
### Configuring an Email Service for the Client Recommendations Inbound Email Handler
### Create the Email Service
From Setup, enter Email Services in the Quick Find box. Select Email Services and select 'New Email Service'. 

1. Enter a name in the 'Email Service Name' field. The example uses Client Referral Email Service
2. In the 'Apex Class' field, type RecommendationsInboundEmailHandler
3. Check the 'Activate' box
4. Select 'Save and New Email Address'

![](https://raw.githubusercontent.com/Salesforce-org-Impact-Labs/01HousingandHomelessness/f2b468ebdbab7af8014edfb96ab8c299f129a42e/docs/images/New_Email_Service.png)

### Create a New Email Address
1. In 'Email Address Name' and 'Email Address' you can enter the name of your choice. 
2. Check the 'Active' box to activate the email address. 
3. In the 'Context User' field, select a user that has System Administrator privileges. This user will be the owner of any record created by the inbound email handler.
_Note: Create a special context user so that it doesn’t become inactive._
4. Select 'Save'

![](https://raw.githubusercontent.com/Salesforce-org-Impact-Labs/01HousingandHomelessness/e26879b1ed4e5eac1ea75f8a7470171f25b3c998/docs/images/New_Email_Address.png)

5. In the 'Email Addresses' section, copy the Email Address you just created it. It will be a very long email address that begins with the Email Service Name you used. 

![](https://raw.githubusercontent.com/Salesforce-org-Impact-Labs/01HousingandHomelessness/549b88e7011090585790152d3efcf8c5b7296899/docs/images/Complete_Email_Service.png)

### Create Your Organization-Wide Email Address
After you create the Email Address, make it an Organization-Wide Email so that you can use this email address as the Reply-To email in messages to your clients. Match the name to your organization.




### Data Setup
To import provider and service records, you can use an aggregator account with a supported aggregator or you can create records manually.

***


### Custom Metadata
From Setup, search for Custom Metadata Types in the Quick Find box. Select Manage Records on the Referral Recommendations Setting.

Edit the Organizational Defaults and set your default latitude/longitude , your maximum distance, and email address.

To use a tool to find coordinates for your default address, see: [Latitude and Longitude Finder on Map Get Coordinates](https://www.latlong.net/).

***


### Account
Create one or more accounts to represent providers

***


### Services
In the refrec__Service__c object, add one or more Services that the Provider provides and fill out all the information. Be sure to populate its location fields (lat/long) with values close to where you sample contact is located

On the related tab, also add its operating hours.

***


### Contact
Create a contact to represent someone you want to create a referral for. Their geolocation (uses the Other Address field by default) and age needs to match the service to be able to see it.