
# Installation
## google setup.
Before using this web page, you have to setup an ID Client Auth for this web site.
On your Google Could Platform select API and Services / Identifier.
Create an ID Client Identifier with theses parameters : 
- Application type : Web.
- Name : Boond Candidate workflow (_could be any name_)
- Then enter the URI on your web site.
Record the Client ID key and the Client secret key.

Copy the keys values in the file assets/cfg/settings.json 
You are now able to connect to your Google Mailbox.

## Boondmanager setup
Connect to your Boond Manager workspace with a admin user.
Go to "Administration / Espace Developpeur" and the select "API/Sandbox".

Note the Client Key and the Client token.
These keys are not mandatory but are handful to enable Boond's automatic authentication.

In the Setting menu of the Web application, choose you Boond Manager settings : 
- Select if you are using the Sandbox or the Production site.
- Give the Client Key and Client token for auto login.
