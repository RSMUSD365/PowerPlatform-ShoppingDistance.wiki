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



The Count of Reservations by Day graph displays the number of reservations made by day at each store. 
* 	The Count of Reservations by Day graph displays the number of reservations made by day at each store. 
* 	The Count of Reservations by Day graph displays the number of reservations made by day at each store. 
* 	The Count of Reservations by Day graph displays the number of reservations made by day at each store. 
* 	The Count of Reservations by Day graph displays the number of reservations made by day at each store. 
* 	The Count of Reservations by Day graph displays the number of reservations made by day at each store. 
* 	The Count of Reservations by Day graph displays the number of reservations made by day at each store. 
* 	The Count of Reservations by Day graph displays the number of reservations made by day at each store. 
* 	The Count of Reservations by Day graph displays the number of reservations made by day at each store. 