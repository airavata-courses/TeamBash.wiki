#Data Ingestor Responsibilities: 
   1. Accept users input and return an acknowledgement.
   2. Outputs a Data file URL
      * Refer to https://aws.amazon.com/noaa-big-data/nexrad/  
      * '/\<Year>/\<Month>/\<Day>/\<NEXRAD Station>/\<filename>'  
      * '\<filename>' is the name of the file containing the data (compressed with gzip).  
      The file name has more precise timestamp information.
   3. Advanced Track  
      * Real Time triggers using Amazon Simple Queue Service or Amazon Lambda NoOps.  

#Data Ingestor Specifications:
  ** 1. Language/Framework :** Python/Flask  
  
   **2. Input              :** The API Gateway will send the data from UI in the given style:  
                             '/userid/year/month/day/station-code/'     
  
  ** 3. Output             :** A download url of the given form :   
                         'https://noaa-nexrad-level2.s3.amazonaws.com/year/month/day/station-code/filename.gz'            
  
  ** 4. Functionality      :** Once the input to the service matches with @app.route pattern,   
                          the function _generateMyURL()_ will be invoked.  
                          This function will take _year,month,day and station-code_ from the request   
                          as arguments. The service will first check if the year and month are valid.  
                          For instance according to the official documentation :   
                          (`https://aws.amazon.com/noaa-big-da/nexrad/`)  
                          there are no records in the public s3 bucket of _Nexrad_ before 1990 June.   
                          If the user has given a faulty input, error handling  procedure kks in and   
                          returns the appropriate HTML response to the I Gateway.  

   Implementation Details: We have utilized the _boto_ library - A Python interface to Amazon Web Services
                            (`http://boto.cloudhackers.com/en/latest/`) for connecting to the public s3 bucket
                           of _Nexrad_. The _Nexrad_ bucket keys have the time they were logged associated with
                           them.Given the user input ,we can set up a partial key for the s3 bucket and search 
                           through the records which has the partial key.Once we find one record which matches
                           the given partial key, we add them to the finalURL variable which will be send 
                           as _json_ object to the API Gateway.

  Testing Details       : We have provided simple unittest cases for success and faulty links.We have utilized
                          _unittest_ package provided by Python(_http://flask.pocoo.org/docs/0.11/testing/_) .
                        