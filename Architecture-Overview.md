Architectural Style
--------------------------------------------------------------------------
The system follows a microservices architecture where each service operates independently with its own database and business logic.

-->Domain-Driven Design
Each service represents a bounded context:

- User Context → User, Role  
- Mentorship Context → Mentorship lifecycle  
- Messaging Context → Message, Conversation  
- Event Context → Events  
- Opportunity Context → Opportunities  

-->Service Interaction
Services communicate via REST APIs and are discovered dynamically using Eureka.

Example flow:
Client → API Aggregator → Target Service → Database

--> Key Design Decisions
- Microservices for scalability  
- Database per service  
- API Gateway pattern  
- Loose coupling between services  