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
>       **Answer: No**
   * 	“Do you or anyone in your party have a temperature greater than 100 degrees?”	
>       **Answer: No**
   * 	“Have you or anyone in your party been exposed to COVID-19 in the last 14 days?”		
>       **Answer: No**
   * 	“Do you attest this is an accurate representation of symptoms and exposure details?”	
>       **Answer: Yes**





The Count of Reservations by Day graph displays the number of reservations made by day at each store. 
* 	The Count of Reservations by Day graph displays the number of reservations made by day at each store. 
* 	The Count of Reservations by Day graph displays the number of reservations made by day at each store. 
* 	The Count of Reservations by Day graph displays the number of reservations made by day at each store. 
* 	The Count of Reservations by Day graph displays the number of reservations made by day at each store. 
* 	The Count of Reservations by Day graph displays the number of reservations made by day at each store. 
* 	The Count of Reservations by Day graph displays the number of reservations made by day at each store. 
* 	The Count of Reservations by Day graph displays the number of reservations made by day at each store. 
* 	The Count of Reservations by Day graph displays the number of reservations made by day at each store. 