## Required Licences

* Microsoft Power Apps 
* Microsoft Power BI 
* Power Automate
* XRM Toolbox
* Encodian “Create QR Code” power automate connector

## Installation and Configuration Instructions

### 1. Download the latest Retail Cleaning release package from GitHub.
### 2. Install the solution into your environment.
### 3. Configure connections for flow.
* 	Edit the “Reservation - On Create Update Name and send QR Code Email” 
* 	Click the Edit button on the Power Automate Screen
* 	Update connections as needed                                                                                                                                       
* 	Update the Encodian connection seen below
* 	If you have an API key, update API field on Encodian action. If you do not have an API key, you can sign up for a free 30 day trial here-> https://www.encodian.com/products/encodian-for-microsoft-power-automate/#pdfTrial.
* 	Configure the Common Data Service (current environment) by clicking the + button. The page will navigate away and refresh with the connectors showing as connected.
* 	Click Continue to complete the setup of the connections and then Save to finish configuring the Flow
* 	Close the window for the “Reservation - On Create Update Name and send QR Code Email” to return to the Shopping Distance solution screen
* 	Edit the “Reservation - On Deactivate Update Timeslot Reservation Count” flow and verify the connections are setup for Common Data Services (Current Environment).
* 	Click Continue on the Connection Screen
* 	Click Save on the editor screen to finish configuring the flow
* 	Close the window for “Reservation - On Deactivate Update Timeslot Reservation Count” to return to the Shopping Distance solution screen
* 	Edit the “Daily - Create Timeslots for 14 Days from Today” flow and verify the connections are setup for Common Data Services (Current Environment).
* 	Click Continue on the Connection Screen
* 	Click Save on the editor screen to finish configuring the flow
* 	Click the window for “Daily - Create Timeslots for 14 Days from Today” to return to the Shopping Distance solution screen
* 	Edit the “Reservation - On Create Update Timeslot Reservation Count” flow and verify the connections are setup for Common Data Services (Current Environment).
* 	Click Continue on the Connection Screen
* 	Click Save on the editor screen to finish configuring the flow
* 	Close the window for “Reservation - On Create Update Timeslot Reservation Count” to return to the Shopping Distance solution screen
* 	Edit the “One Time - Create Timeslots for Initial 14 Days” flow and verify the connections are setup for Common Data Services (Current Environment).
* 	Click Continue on the Connection Screen
* 	Click Save on the editor screen to finish configuring the flow
* 	Close the window for “One Time - Create Timeslots for Initial 14 Days” to return to the Shopping Distance solution screen

## Load Data into the System
### 1. Load sample data or setup your own master data
* 	The sample release will include Sample-Store.xlsx, Sample-TimeslotTemplate.xlsx, and Sample-TimeslotTemplateDetails.xlsx
### 2. Configure the Timeslot Templates to fit your needs
* 	Select Timeslot Template from the site map on the left
* 	Select New
* 	Enter in General information of the Timeslot Template
* 	Save and Close




