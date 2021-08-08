**Overview:**

The ESS(Event Streaming Service) Library is the analytics library used to track the clickstream events on the app. The ESS library establishes a connection with the ESS services and then pushes the events.

The events are pushed to a QueueFile as they are generated. There are two triggers that push the events from the app to the ESS service in the background. 
* Once the events count reaches 20(current size defined in the code). 
* As and when the app is moved to the background. 

**Error Logging:**

If there is any failure in sending out the events to ESS service, the error is logged to Firebase. 

**Environments:**

The ESS service is available for the 3 different environments we have in the ecosystem. (namely dev, stage, production)
