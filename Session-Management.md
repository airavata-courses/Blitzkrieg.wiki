## Description:
Session Management micro-service tracks all user activities which can be used to monitor errors and user-activity trends.

## How to run Session Management micro-service?

### Pre-requisites:
1. JAVA 8
2. Zookeeper
3. Kafka
4. JAVA_HOME environment variable needs to be set to the JAVA installation directory.
Refer: https://www.java.com/en/download/

Go to /sessionmanagement folder in the repository.  

### Other dependencies:
Zookeeper should be running before starting the Session Management micro-service. <br>
To install and configure Zookeeper and Kafka refer: https://www.c-sharpcorner.com/article/step-by-step-installation-and-configuration-guide-of-apache-kafka-on-windows-ope/

### Starting the microservice:
1. `mvn clean install`  
2. `mvn spring-boot:run`

**Note: The Session Management micro-service will run on port 8084**
