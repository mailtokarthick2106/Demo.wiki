Below are the components/Services we developed in this project and it is bundled as micro service project.

###Angular UI : 
                We build angular UI(Responsive nature, cross platform) integrated with Spring Boot Back End Service. 

###ServiceRegistration:
             Eureka has a server and client component.  It allows automatic detection of network locations for service instances, which could have dynamically assigned addresses because of auto-scaling, failures, and upgrades.The key part of service discovery is the registry. I used Netflix Eureka for this project. Eureka is a good example of the client-side discovery pattern, when the client is responsible for determining the locations of available service instances (using a registry server) and load balancing requests across them.

###ServiceGateway:
            We use Netflex Zuul and its main purpose is used for dynamic proxy and security.
Zuul will serve as our API gateway. This, along with the service discovery of Eureka, makes setting up new services a breeze. It will register with a Eureka server and automatically set up dynamic routing based on other services that are also registered with Eureka to provide access to our APIs through one singular point.

###ConfigServer:
             Spring Cloud Config is horizontally scalable centralized configuration service for distributed systems. It uses a pluggable repository layer that currently supports local storage, Git, and Subversion. We will get user authentication service database property from this service.

###UserAuthentication-Service:
                   This service is used to authenticate our service.Once login credentials are provided and submitted, this service will authenticate the user and send token as response.This token will be used across application for authentication.This service uses sql server database as backend.

###NoteService:
              This service will have note specific information.We can fetch notes w.r.t logged in user, insert new notes, delete note, update note.And also we are  listing notes on state basis on clicking on header toggle button.This service uses Mongo as a backend database.

###CategoryService:
             This service will add and fetch list of categories for notes.This service uses Mongo as a backend database.

###Docker Compose:
             Compose is a tool for defining and running multi-container Docker applications. With Compose, you use a YAML file to configure your application’s services. Then, with a single command, you create and start all the services from your configuration.