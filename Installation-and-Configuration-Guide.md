## Required Technologies/Licenses

* Microsoft Power Apps 
* Microsoft Power BI 
* Power Automate
* XRM Toolbox
* Encodian “Create QR Code” power automate connector

# Installation and Configuration Instructions

### 1. Download the latest Shopping Distance release package from GitHub [here](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/PortalRetailDistance_1_0_0_12_managed.zip)
![Release Package Download](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/Release%20Package%20Download.png)
### 2. Install the solution into your environment.
### 3. Configure connections for flow.
* 	Edit the “Reservation - On Create Update Name and send QR Code Email” 
* 	Click the Edit button on the Power Automate Screen
* 	Click the + button on the Power Apps Notification Connection
![Flow connection](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/Flow%20connection%20screenshot.png)
* 	Update the Encodian connection seen below
![Encodian connection](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/Encodian%20Screenshot.png)
* 	Configure the Common Data Service (current environment) by clicking the + button. The page will navigate away and refresh with the connectors showing as connected.                                                                                                                                                                                                          
* 	Click Continue to complete the setup of the connections and then Save to finish configuring the Flow
* 	Close the window for the “Reservation - On Create Update Name and send QR Code Email” to return to the Shopping Distance solution screen
* 	Confirm the “Reservation - On Deactivate Update Timeslot Reservation Count” flow and verify the connections are setup for Common Data Services (Current Environment).
* 	Close the window for “Reservation - On Deactivate Update Timeslot Reservation Count” to return to the Shopping Distance solution screen
* 	Confirm the “Daily - Create Timeslots for 14 Days from Today” flow and verify the connections are setup for Common Data Services (Current Environment).
* 	Close the window for “Daily - Create Timeslots for 14 Days from Today” to return to the Shopping Distance solution screen
* 	Confirm the “Reservation - On Create Update Timeslot Reservation Count” flow and verify the connections are setup for Common Data Services (Current Environment).
* 	Close the window for “Reservation - On Create Update Timeslot Reservation Count” to return to the Shopping Distance solution screen
* 	Confirm the “One Time - Create Timeslots for Initial 14 Days” flow and verify the connections are setup for Common Data Services (Current Environment).
* 	Close the window for “One Time - Create Timeslots for Initial 14 Days” to return to the Shopping Distance solution screen

***

## Load Data into the System
* Sample data will be provided. Please use the data from here when importing into your solution **Zip file**
* Links in the following steps will take you to the raw data, please use the files downloaded in the **Zip file** to import.
![Zip Download](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/Shopping%20Distance%20ZIP.png)
### 1. Load sample data or setup your own master data
* 	The sample release will include (Timeslot Template Github.csv, Timeslot Template Details Github.csv, and Time Zone Github.csv)
### 2. Open the Model Driven App, to upload sample data.
* 	From the solution, select the ellipsis to 'Play' the application.
![Model Driven Play](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/Model%20Driven%20App%20Login.png)
### 3. Configure the Timeslot Templates to fit your needs
* 	Select Timeslot Template from the site map on the left
* 	Import the sample data by selecting the Dropdown on Import from Excel and select Import from CSV. 
![Timeslot Template csv](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/timeslot%20template%20csv.png)
* 	[Timeslot Template Sample Data](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/Timeslot%20Template%20Github.csv)
* 	Confirm mappings, and select Continue.
* 	If you will be adding additional custom Timeslots that do not require bulk creation - Select New
![Timeslot Template Data](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/Load%20Data%20into%20System%20with%20New.png)
* 	Enter in General information of the Timeslot Template
* 	Save and Close
### 4. Configure the Timeslot Template Details to fit your needs
* 	Select Timeslot Template Details from the site map on the left 
* 	If you will be adding custom data - Select the Dropdown associated with Export to Excel and select Static Worksheet
* 	Enter Timeslot Template Details into the excel sheet and modify as needed
* 	If you will be using the sample data - Import the sample data by selecting the Dropdown on Import from Excel and select Import from CSV. 
* 	Confirm mappings, and select Continue.
* 	![Timeslot Template Details Data](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/Timeslot%20Template%20Details%20Load%20Data.png)
### 5. Configure the Time Zones
* 	Select Time Zone from the site map on the left 
* 	Import the data by selecting the Dropdown on Import from Excel and select Import from CSV. 
* 	Confirm mappings, and select Continue.
* 	Import [Time Zone file](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/Time%20Zone%20Github.csv)
* 	Do not modify these records
### 6. Configure the Stores to fit your needs
* 	Select Store from the site map on the left
* 	Select New
![Store Data](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/Stores%20Load%20data%20New.png)
* 	Enter in General information of the Store
![Pic3](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/Pic_3.png)
* 	Save and Close

***

## Define Security Roles and Share with Users
### 1. Add Security Roles to the users: Shopping Distance Admin or Shopping Distance Employee
https://docs.microsoft.com/en-us/dynamics365/marketing/admin-users-licenses-roles 
### 2. Share the "Shopping Distance Power App" with your employee user accounts
https://docs.microsoft.com/en-us/powerapps/maker/canvas-apps/share-app

***

## Configure Flows and Business Processes
### 1. Confirm Configuration
* 	Load all sample data and configure to your needs prior to running flows: Timeslot Templates, Timeslot Template Details, Time Zone
### 2. Run the flow: One Time - Create Timeslots for Initial 14 Days
* 	Turn on the flow                                                        
![turn on flow](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/Pic_4.png)
* 	Run the flow                                                        
![run the flow](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/Pic_5.png)
### 3. Turn on flow: Reservation - On Create Update Name and send QR Code Email

### 4. Turn on flow: Reservation - On Create Update Timeslot Reservation Count

### 5. Turn on flow: Reservation - On Deactivate Update Timeslot Reservation Count

### 6. Turn on flow: Daily - Create Timeslots for 14 Days from Today


***
## Install PowerBI
* 	Download the ShoppingDistancePowerBI.pbix file from GitHub
* 	Double click the file to open in Power BI Desktop, and select 'Transform data' ![BI step1](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/PowerBI1.png)
* 	Select the URL query, and paste your environments URL into the Current Value box ![BI step2](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/PowerBI2.png)
* 	Select the rsm_Reservation, rsm_Timeslot, and rsm_Store querie and click 'Edit credentials' 
                                                            
       ![BI step 3](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/PowerBI3.png)
* 	Sign in with your admin credentials, then click 'Close and apply'
        
       ![Save and close](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/PowerBI4.png)
* 	Click 'Publish' and select a workspace ![publish](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/PowerBI5.png)
* 	Navigate to app.powerbi.com, select the workspace you just published to, and click 'Reports'
* 	Click the ShoppingDistancePowerBI report to open, then click 'Pin a live Page'  ![BI final](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/PowerBI6.png)
* 	Create or select a dashboard to pin the report to.
* 	In the workspace, in Datasets, click the ellipses, and under Scheduled refresh, set “Keep your data up to date” to On, set “Refresh frequency” to Daily, then select Apply.         
       ![Refresh](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/PowerBI7.png)
## Install the Power BI Dashboard
* In the online Power BI service, ensure that the dashboard is shared with you
> i. Login to access this dashboard at https://app.powerbi.com/home

> ii. Select a workspace and view your dashboard

* In the Power Platform admin center, select an environment
                                                        
![BIAdmin](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/pic_6.png)

* Click into your environment 
![Environment URL](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/Biurlinstall2.png) 

* Copy environment URL, save for PowerBI embedding 
![URL](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/Biurlinstall3.png)

* In Settings > Product > Features > Embedded content set Power BI visualization embedding to On, then select Save
* In the Model-driven Power App, navigate to Dashboards and select New > Power BI Dashboard

![Dashboard](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/Pic_7.png)

*  Select the Workspace and Dashboard
* Click save

## Share the Power BI Report
*  In the online Power BI web service, ensure that the dashboard is shared with you
> i. Login to access this dashboard at https://app.powerbi.com/home
> ii. Select the report to open it
*  Select the Share button in the top right of the screen

![Share](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/pic_8.png)
*  Grant access to the user you would like to share the report with
* Select the check boxes of which permissions you’d like to user to have 

![Share2](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/pic_9.png)

* Select Share

_Validation: the user account that was granted access will see the report within the correct environment under the "Reports” tab_
 
## Embed the Power BI Report in the Model Driven App Dashboard URL
***
*  Select the dashboard or add a new dashboard by navigation through Power Apps Solution > New > Dashboard 
*  Select IFrame

![Last](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/LastBI.png)

*  Open up Power BI web service > Select workspace > Reports > Select Report > File > Embed
*  Copy the https:// link and paste into the IFrame URL section of the Insert Iframe dialog box
*  Name and Label the IFrame
*  Select Ok
*  Save and Close the Dashboard Editor

# Solution Transfer
### 1. Provision the portal
* 	There are two portal types you can create: Custom or Starter
* 	From existing environments make.powerapps.com home screen, under make your own app, select template “portal from blank”. Update all necessary fields
![Provison](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/provision%20portal.png)!
* 	Wait for portal to finish provisioning, this can take some time
* 	On creation of the portal, determine if it is a Custom or Starter portal based on the label of the website name. 
### 2. Deactivate existing records
* 	Open Portal Management App
https://docs.microsoft.com/en-us/powerapps/maker/portals/configure/configure-portal 
* 	Deactivate all: Web pages, page templates, web templates, content snippets, web link sets (Select All Records)
![deactivate records](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/Portal2.png)
### 3. Install the XRM Toolbox (https://www.xrmtoolbox.com/ ) and Set up New Connection
* 	Navigate to connect and select New Connection. If MFA is used click on the Multi Factor Authentication connection method and follow the instructions in the "Create a connection using OAuth / MFA" section of this article: https://www.xrmtoolbox.com/documentation/for-users/connecting-to-an-organization/. Otherwise you can use the Connection Wizard connection method.                                                             
![Connection Wizard](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/Portal3.png)
* 	Connection Wizard, insert the Org URL from Model driven app 
* 	Click Next and enter User credentials
* 	Enter the Connection Name 
### 4. Install portal record mover tool in XRM Toolbox
* 	Once connected to environment, Search for “Portal Records Mover” ![XRM ToolBox](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/Portal4.jpg)
* 	If not found, Navigate to Configuration button select Tool Library 
* 	Search for Portal Records Mover and Install
### 5. Portal Records Import
* 	Get  respective .xml file from GitHub 
* 	If you are using a custom portal, use ShoppingDistancePortal (1).xml. If you are using a starter portal, use ShoppingDistance_StarterPortal.xml.
* 	In portal records mover tool, select “Import Records” button from ribbon
* 	Browse the file, and select Import 
* 	Leave Web File cleaning as “Yes” then click OK          
![warning](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/Portal5.png) ![Records import](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/Portal6.png)
* 	Allow import to finish
### 6. Clean up web resources
* 	Open Portal Management App
* 	Refresh all web pages
* 	Navigate to the Web Roles under Security
>     i.	Open the Authenticated Users Record
>     ii.	Select Related
>     iii.	Entity Permissions, select Add existing entity permission

![Authenticate Users](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/Portal7.png)
* 	"Add" existing records - Contact: Reservation, Global: Time Slots, Global: Contacts, Global: Store ![Add records](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/Portal8.png)

### 7. Update header and footer lookups on website custom portal record
* 	In portal management, open websites “Custom Portal” record
* 	Update Header and Footer Template lookups to "Header" and "Footer" records    ![Header/footer](https://github.com/RSMUSD365/PowerPlatform-ShoppingDistance/blob/master/docs/images/Portal9.png)

### 8. Navigate to Portal URL and Confirm UI
* 	There is a refreshing period, this may take some time, before updates are displayed in portal
* 	Refresh the Portal app manually, if this does not update automatically

