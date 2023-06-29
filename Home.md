 # Functionnal and Technical documentation for  DotNet-Project-8

## 1) Application's architecture

![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/b3b2c667-4ec6-49f2-b4bf-5d80f7b44cd4)



- 1 User Interface, as an ASP.NET Core Web App (MVC) using .Net6.0, in a Docker container.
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
     - we need to simulate connection to the application by to different users. One user (test1) is using Google Chrome as browser, the other one (test2) is using Mozilla Firefox.
     - They both log in, the select the same Consultant in the list (ex: consultant 1 = Jessica Wally) and they look at the same schedule (ex: Friday, June 30th 2023 at 2pm).
     - user Test1 books the appointment first (with success), while user 2 is still looking at the different schedules. In the Database, the ConsultantCalendar gets updated : this schedule is marked as "not available" and the RowVersion is updated. A line is also Created in the Appointment table.
     - Then, when user Test2 clicks on the same appointment just a few seconds later, he gets a message indicating "this schedule is no more available, please choose another one), and he's redirected to the page where he needs to choose the consultant. If he choose the same one, the schedule he was looking for a moment before is no more available (not visible) and indeed he needs to choose another one.
     - This way, we handled concurrent booking of the same schedule.

## 2) Application's load test report

Web Performance and Load test functionality is no more available in Visual Studio (since VS2019).
In order to test the different endpoints of the application, and to do a load test for up to 3000 concurrent users, we used **ApacheJMeter**, as a complement to Swagger and Postman.

Here is an example of a load test for 3000 concurrent users for all the GET requests :

### 1- Configuration of the Thread group
![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/77173c32-0b1c-4db8-89ab-027ec69c2873)

2- Configuration of the HTTP Request :
![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/02cc6c35-f2ed-4bcb-8b64-fd76aa596161)

3- Test result in an aggregate report :
![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/00e6d548-df90-4604-bb94-dc459998bf23)

4- Test result in a Results Tree View :
![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/08c109f0-39a3-4cf3-8c7c-f67dd308060a)
![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/324309c8-fd8b-41fd-a65e-680b28e21999)
![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/2acf886d-ff0a-4a65-8609-68e2007586b3)

