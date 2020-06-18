## Objective
* 	Leverage Power Apps, Microsoft Portals, and CDS to gather information about the health of customers being admitted into a store in the hope of reducing the spread of COVID-19.
* 	Keep an accurate count of the number of customers in the store by utilizing the live count in the Power Apps. Use this to better cooperate with social distancing guidelines. 

## Scenario
* 	Steven is an employee tasked with working the front door where he will collect survey data on customers coming into the store and keep a live count of healthy customers being admitted. Before the store opens, he sets the location to ensure the data is being properly collected against that specific store. The capacity will be defaulted to whatever maximum was set in the admin settings.
* 	As the store opens, a customer, Stacy, arrives at the store with her two kids. Steve begins the questionnaire with her. Since she has two kids with her, Steven noted that she has 2 kids with her to bring the total number of people entering to 3. Due to Stacy’s answers to the survey, she was determined healthy and was allowed entry.
* 	Ryan, feeling a bit sick, comes to the store alone and starts the survey. He answer yes to the question “Do you have a temperature of over 100?” due to this he was not granted entry and Steven turns him away, however this useful data from Ryan’s survey is still collected.  
* 	Later on in the day, capacity has been met. Two individuals come to the store and take the survey, both are healthy but cannot be admitted due to the store being at max capacity. Steven gathers their data and adds them to the ‘queue’ so that when shoppers currently in the store leave, they may enter. A shopper leaves and Steven decreased the live count by 1, then adds the first individual from the queue, which automatically increments the live count once again. The other individual does not want to wait and leaves the line, Steven removes them from the queue. 
* 	Debbie, a shopper who had made a reservation for a 1:30pm-2:00pm timeslot through the portal app arrives and shows Steven her QR code that was generated for her in her reservation confirmation email. Steven scans her QR code and sees her survey is already filled out. Steven admits her into the store, or if the store is at capacity adds her to the top of the Queue skipping the customers without a reservation. 

## Technology
* 	Power Apps
* 	Power BI
* 	Power Automate 
* 	Power Apps Portal
* 	Encodian

## Technical Set Up
### Set Up
1. Set up the stores for customer tracking. (Model-Driven App)
   * 	Use the ‘+ New’ button to create a new Store record. 
   * 	Update all fields: Store Name, Store Address, Store Street, Time Zone, Timeslot Template, Store Capacity, and Owner.
2. Set up the timeslot templates to create reservation durations. (Model-Driven App)
   * 	Use the ‘+ New’ button to create a new Store record. 
   * 	Set the duration of the timeslot template, use this duration as the Name. Update Owner.
3. Set up Time Zones. (Model-Driven App)
4. In the top ribbon, Import from Excel button, Import 4 US time zones using excel sheet provided (Do not modify).Set up the timeslots template details by importing excel data worksheets. (Model-Driven App)
   * 	Navigate to timeslot template details view. 
   * 	In the top ribbon, Import from Excel
   * 	Import preconfigured timeslot template details worksheet for all each slots templates (15 min, 30 min, 45 min, 60 min). More can be added manually.
5. Set up the PowerApp for assessment collection. (Canvas App)
   *    Use the drop down in the ‘Store’ field to select the store where all Assessment records created will be mapped to. Note the ‘Capacity’ is defaulted depending on store selected.	
### Reservations (Portal)
1. Register / Sign in
   * 	On log in page select register (if not done already) and enter in email address
   * 	Create user name, password and confirm password
   * 	Enter in First and Last name as well as any additional contact information
2. Making a reservation
   * 	Select the store location and any date within the next 2 weeks.
   * 	Search for available time slot and choose one that is not at capacity
   * 	Select make reservation 
3. Reservation Confirmation criteria
* 	“Are you or anyone in your party experiencing COVID-19 symptoms?” 	
> **Answer: No**
   * 	“Do you or anyone in your party have a temperature greater than 100 degrees?”	
> **Answer: No**
   * 	“Have you or anyone in your party been exposed to COVID-19 in the last 14 days?”		
> **Answer: No**
   * 	“Do you attest this is an accurate representation of symptoms and exposure details?”	
> **Answer: Yes**
4. Confirmation email
   * 	On submission of a assessment where entry is deemed allowed, a confirmation email with reservation number, date and time, store, and QR code will be sent using Power Automate 
   * 	A link will be sent in the email to navigate the recipient to the portal to make new reservation or cancel existing one  
5. Reservation Request denied
   * 	If any questions other than “Do you attest this is an accurate representation of symptoms and exposure details?” are answered **Yes**, ‘Entry’ and ‘Add to Queue’ buttons will be disabled and ‘Turn away’ will be enabled 
   * 	If “Do you attest this is an accurate representation of symptoms and exposure details?” is answered **No**, Entry’ and ‘Add to Queue’ buttons will be disabled and ‘Turn away’ will be enabled.
6. Entry denied email
   * 	On submission of a survey where entry is denied, an email will be sent stating that entry will not be allowed and reservation will not be created.
   * 	Contact information for Customer Service will be provided. 
7. My Reservations
   * 	From this tab a customer will see a list of their reservations with planned arrival times.
   * 	Here they can cancel any reservations previously made.
### Canvas App Assessment Intake
1. Gather general information
   * 	Fill out First and Last name fields
   * 	“Are you shopping with children?” If **Yes**: a field will be shown to input the Number of shoppers including children. If **No**, the ‘Live Count’ will be defaulted to 1. This will update the Live Count accordingly.
2. Entry / Ass to Queue criteria
* 	“Are you or anyone in your party experiencing COVID-19 symptoms?” 	
> **Answer: No**
   * 	“Do you or anyone in your party have a temperature greater than 100 degrees?”	
> **Answer: No**
   * 	“Have you or anyone in your party been exposed to COVID-19 in the last 14 days?”		
> **Answer: No**
   * 	“Do you attest this is an accurate representation of symptoms and exposure details?”	
> **Answer: Yes**
3. Enter
   * 	Only with the answers above will the ‘Enter’ and ‘Add to Queue’ buttons be enabled
   * 	If live count is at capacity the enter button will be disabled
   * 	Enter button: Resets the survey and updates the ‘Live Count’ by 1 + the ‘Number of People’, saves Assessment record, allows customer entry to the store, ‘Entry Time’ and ‘Entry Allowed’ flag is set to True.
4. Add to queue
   * 	Add to Queue button: Resets survey and places shopper in queue gallery, saves Assessment record, adds customer to waiting line for entry into the store.
   * 	In the queue, shoppers first name, last name, # of People, and Reservation time (if they had a reservation) are shown as well as two icons; ‘plus’ and ‘trash can’
   * 	‘Plus’ icon in Customer Queue: on select, removes shopper from queue gallery, updates live count by ‘# of people’, and updates the Assessment records ‘Entry Time’ and ‘Entry Allowed’ flag is set to True.
   * 	‘Trash can’ icon: on select, removes shopper from queue gallery. ‘Entry Time’ is not recorded.
5. Turn away criteria
   * 	If any questions other than “Do you attest this is an accurate representation of symptoms and exposure details?” are answered **Yes**, ‘Entry’ and ‘Add to Queue’ buttons will be disabled and ‘Turn away’ will be enabled 
   * 	If “Do you attest this is an accurate representation of symptoms and exposure details?” is answered **No**, Entry’ and ‘Add to Queue’ buttons will be disabled and ‘Turn away’ will be enabled.
6. Turn away 
   * 	Turn away button: Resets the survey, does not update live count, and saves Assessment record with the ‘Entry Allowed’ flag set to No. ‘Entry Time’ is not recorded.
### Reservations (Canvas App)
1. Scan QR codes
   * 	Customer presents employee the QR code that was generated for them in their confirmation email.
   * 	Once QR code is scanned, the survey will auto populate to the responses collected at the time the customer made their reservation, reservation time and number is displayed in top left hand corner.
   * 	If live count is at capacity the enter button will be disabled
2. Assessment with reservation added to queue
   * 	In the scenario where a customer with reservation shows up to the store and there is a queue for entry, their reservation will allow them to skip walk in customers in the waiting line.
### Data management / analysis (Model-Driven: Admin)
1. Granular view of data created from portal and power app (Assessment and Reservation records)
2. Configuration records are created for initial setup (Timeslot Templates, Timeslot Template Details, Time Zones, Stores)
3. Open the Shopping Distance Dashboard
   * 	The Active Assessments graph displays the assessments by entry/non-entry at each store. This is be used to track customer’s exposure to COVID 19.
   * 	The Active Reservations list displays active reservations made by customers. This displays Reservation ID, Contact Name, Date, Arrival Start and Arrival End.
   * 	The Count of Reservations by Day graph displays the number of reservations made by day at each store. 

***
   * 	_Note: The executor of this scenario should understand cases and be able to explain what functionality user can setup and implement with cases_

### Disclaimer
This application template (“Application”) is a sample and may be used with Microsoft Power Platform for dissemination of reference information only. This Application does not constitute audit, tax, consulting, business, financial, investment, legal or other professional advice, and you should consult a qualified professional advisor before taking any action based on the information herein. RSM US LLP (“RSM”), its affiliates and related entities are not responsible for any loss resulting from or relating to reliance on this Application by any person. Customer bears the sole risk and responsibility for any use of this app. RSM does not warrant that the app or any materials provided in connection therewith will be sufficient for any purpose. Sample data included in this Application are for illustration only and are fictitious. No real association is intended or inferred.
RSM US LLP is a limited liability partnership and the U.S. member firm of RSM International, a global network of independent audit, tax and consulting firms. The member firms of RSM International collaborate to provide services to global clients, but are separate and distinct legal entities that cannot obligate each other. Each member firm is responsible only for its own acts and omissions, and not those of any other party. Visit rsmus.com/aboutus for more information regarding RSM US LLP and RSM International. 
RSM, the RSM logo and the power of being understood are registered trademarks of RSM International Association. 
© 2020 RSM US LLP. All Rights Reserved.