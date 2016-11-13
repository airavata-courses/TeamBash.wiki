# Team Members:

Janak Bhalla <br>
Manikandan Murugesan <br>
Raghuveer Raavi <br>
Sruthi Ramesh Vani <br>

# Tools Used:
Java: Maven, Jersey for REST APIs<br>
Python: FLASK for python<br>
CI/CD: TRAVIS CI, AWS S3, AWS CodeDeploy, AWS EC2, Docker<br>
Database: MySQL<br>
Testing: SOAP UI, Junit<br>
OAuth: Google Services<br>

#Containerization:
Each microservice is contained in separate Docker. Before building a docker image it checks on the instance if docker is installed or not. If not, it installs docker and removes the already running service.
After that, it builds the docker image and runs it on the service.<br>

#OAuth:
We have used Google services for performing OAuth. More details can be found from the <a href="https://github.com/airavata-courses/TeamBash/wiki/Security:-OpenID-Connect-and-OAuth">page</a>

#Testing:
We have added unit test cases for each of the microservices. To run the end to end testing, all one has to do is send a POST request to the url http://52.25.123.69:8999/monitor

Depending on whether all the services are running or not, the respective message will be displayed to the user.

We have written a service called "Monitor" which performs end to end testing on the product. The service sends the possible input the user can send to the first service. Whatever output is returned from the first service is passed over to the second service and so on. It does end to end testing as well as acceptance testing for the possible input. Incase a service fails, it notifies the user which service fails so that it could help with debugging.

For the capacity testing part, we flooded each of our services by sending requests using SOAP-UI software. The number of threads which sent the requests and the corresponding results can be found in the graph. We tried breaking our services and but unfortunately we weren't able to. We tried different cases. But the request time that was mentioned in the instructions was causing a timeout error and we weren't able to find a work around for that. So instead we tried sending multiple requests at the same time and the system handled it. The capacity testing results can be found from the following -

<blockquote class="imgur-embed-pub" lang="en" data-id="i8uGicx"><a href="//imgur.com/i8uGicx">Data Ingestor Load Testing</a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>
<br>
<blockquote class="imgur-embed-pub" lang="en" data-id="qeH0cxo"><a href="//imgur.com/qeH0cxo">Storm Detection Load Testing</a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>
<br>
<blockquote class="imgur-embed-pub" lang="en" data-id="R2bwMiU"><a href="//imgur.com/R2bwMiU">Storm Clustering Load Testing</a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>
<br>
<blockquote class="imgur-embed-pub" lang="en" data-id="ci45QVy"><a href="//imgur.com/ci45QVy">Forecast Triggering Load Test</a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>
<br>
<blockquote class="imgur-embed-pub" lang="en" data-id="YpufJqk"><a href="//imgur.com/YpufJqk">Run Weather Forecast Load Test</a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>
<br>


#Demo:

UI can be accessed using url - http://ec2-52-25-123-69.us-west-2.compute.amazonaws.com:9001/home/. Login using your Google Account.



