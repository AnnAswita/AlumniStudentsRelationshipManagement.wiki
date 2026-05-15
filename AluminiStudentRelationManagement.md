Alumni–Student Relationship Management System
--------------------------------------------------------------------------------------------------------------------------------------------------
--> Overview <--

The Alumni–Student Relationship Management System is a microservices-based platform designed to enhance engagement between students and alumni. It enables structured mentorship, communication, event participation, and opportunity sharing through a distributed architecture.

--> Architecture Summary <--

The system is built using Spring Boot microservices, where each service represents a bounded context:

User Service → User management and authentication
Mentorship Service → Mentorship lifecycle
Messaging Service → Conversations and communication
Event Service → Event management
Opportunity Service → Job and internship opportunities
API Aggregator → Central request routing
Eureka Server → Service discovery

--> Quick Start <--
Start Eureka Server → http://localhost:8761
Start all services (User, Mentorship, Messaging, Event, Opportunity)
Start API Aggregator
Verify all services are registered in Eureka


-> Navigate to detailed sections:

[[Architecture Overview]]
[[Setup and Run Guide]]
[[User Service]]
[[Mentorship Service]]
[[Messaging Service]]
[[Event Service]]
[[Opportunity Service]]
[[Testing and Integration]]
[[Event Storming and Domain Storytelling]]
[[Resilience and Configuration]]
[[Team Contribution]]

--> Repository <--
https://github.com/AnnAswita/AlumniStudentsRelationshipManagement

--> Deployment <--
[[Docker Deployment and Containerization]]