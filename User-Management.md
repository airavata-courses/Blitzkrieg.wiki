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
Zookeeper and Kafka should be running before starting the API Gateway micro-service. <br>
To install and configure Zookeeper and Kafka refer: https://www.c-sharpcorner.com/article/step-by-step-installation-and-configuration-guide-of-apache-kafka-on-windows-ope/

### Run the code 
python3 -m src.\_\_init\_\_

**Note: User Management microservice will run on port 6000.**