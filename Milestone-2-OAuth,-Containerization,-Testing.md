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
We have used Google services for performing OAuth.

#Testing:
We have added unit test cases for each of the microservices.
We have written a service called "Monitor" which performs end to end testing on the product. The capacity testing results can be found from the following -

<blockquote class="imgur-embed-pub" lang="en" data-id="i8uGicx"><a href="//imgur.com/i8uGicx">Data Ingestor Load Testing</a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>

#Demo:

UI can be accessed using url - http://ec2-52-25-123-69.us-west-2.compute.amazonaws.com:9001/home/. Login using your Google Account.



