-->Prerequisites
- Java 21  
- Maven  


--> Run Steps

### Step 1: Start Eureka
cd service-registry  
mvn spring-boot:run  

URL: http://localhost:8761  

Step 2: Start Services

cd user-service → mvn spring-boot:run  
cd mentorship-service → mvn spring-boot:run  
cd messaging-service → mvn spring-boot:run  
cd event-service → mvn spring-boot:run  
cd opportunity-service → mvn spring-boot:run  


Step 3: Start API Aggregator

cd api-aggregator  
mvn spring-boot:run  


--> Ports

| Service | Port |
|--------|------|
| Eureka | 8761 |
| User | 8081 |
| Mentorship | 8082 |
| Messaging | 8087 |
| Event | 8080 |
| Opportunity | 8083 |
| API Aggregator | 8085 |