 Functionnal and Technical documentation for  DotNet-Project-8


- 1 User Interface, as a Single Page Application (SPA), an ASP.NET Core Web App (MVC) using .Net6.0, in a Docker container.
- 1 microservice "appointmentservice" dedicated to booking appointments with consultants, containing 2 Docker containers, managed together with Docker-compose : 
     - api-1 : an ASP.NEt Core Web Api based project, using .Net5.0
     - sqlserver-1 : an SQL server database

- We use Microsoft Identity for user Authentication and JWT for Authorization
- We use the Repository pattern and thin Controllers, users see DTOs, not data from the db
- We use Swagger and Postman to test the API's endpoints
- We use ApacheJMeter to test concurrency and load capacity
- We use Full Calendar to display the dynamic calendar
- we use Http requests (with the javascript's Fetch(uri) method) for the communication between the UI and the microservice
- Concurency handling was managed by adding a RowVersion property (with a [Timestamp] annotation and a byte[] type) to the ConsultantCalendar class => each time a consultantCalendar is modified the RowVersion's value is updated, so if 2 users want to update the same ConsultantCalendar entry, once it has been modified by the first one, it is not available for modification by the second one.


- to test concurrency handling: