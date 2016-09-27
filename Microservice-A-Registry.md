#Registry Responsibilities: 
   1. Accept users username and password and return an the userid if login is successful.
   2. Starts a log for the given user and the requested microservice when the api-gateway calls the startLog function
   3. Logs the end time for the given log row when the api-gateway calls the endLog function

#Data Ingestor Specifications:
  **1. Language/Framework :** Java/DropWizard  
  
   **2. Input              :** The API Gateway can invoke any of the following three services:
                               When the API gateway calls the login module with BasicAuth:  
                                    '/loginUser'
                               
                               When the API gateway calls the startLog module:  
                                    '/registry/startLog/{user ID}/{microservice ID}'     
           
                               When the API gateway calls the endLog module:  
                                    '/registry/endLog/{log ID}'

                               When the API gateway calls the displayLogs module:  
                                    '/registry/displayData/{user ID}'
   
  **3. Output             :** For the login module :
                          On successful login, it returns user id. 
                          When login fails, it returns HTTP 401 error

                          For the startLog module :
                          It returns the log row that was just created.

                          For the endLog module :
                          It returns the log row with the updated endTime

  **4. Functionality      :** The registry module handles the login part as well as the record management for all the micro services that are being invoked. It also allows the user to find all the logs for a particular user id.

 **5. Implementation Details:** We have utilized the DropWizard framework to implement with Hibernate to manage data session.

 **6.Testing Details       :** Unit test cases will be implemented in the next milestone.
