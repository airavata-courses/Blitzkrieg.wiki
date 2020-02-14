## Description
This micro-service provides services for registration, login, user details, and logout. 

## How to run User Management micro-service:

### Micro-service folder:
user_management/

### Pre-requisites:
1) python3 or higher
2) pip3 or higher

### Install required libraries:
pip3 install -r requirement.txt

### Other dependencies:
1. Zookeeper and Kafka should be running before starting the API Gateway micro-service. <br>
To install and configure Zookeeper and Kafka, refer: https://www.c-sharpcorner.com/article/step-by-step-installation-and-configuration-guide-of-apache-kafka-on-windows-ope/ <br>
2. You will have to set up a PostgreSQL database server in your local machine. Update database hostname and credentials in Const.py file.<br>
To install and configure PostgreSQL database server, refer: https://www.postgresqltutorial.com/install-postgresql/ <br>
3. Create a secret key using the following steps. <br>
a. In python prompt run following commands. <br>
```
import os
os.urandom(24)
```
b. Copy the sub-string between quotes and set it in the environment variable with the name SECRET_KEY. <br><br>
example, <br>
b'**asd78ihji&&*(hjkhKjh(*(jkj#$%}{}jkljhjkhjg7uhuj**' <br>
Copy bold part of the generated output.


### Run the code 
python3 -m src.\_\_init\_\_

**Note: User Management microservice will run on port 6000.**