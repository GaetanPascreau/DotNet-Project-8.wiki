 # Functionnal and Technical documentation for  DotNet-Project-8

## 1) Application's architecture

![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/b3b2c667-4ec6-49f2-b4bf-5d80f7b44cd4)


- Starting from the monotithic application, we built 2 microservices :

- 1 User Interface (CalifornianHealthNewPortal), as an ASP.NET Core Web App (MVC) using .Net6.0, in a Docker container.
- 1 service (appointmentservice) dedicated to booking appointments with consultants, containing 2 Docker containers, managed together using Docker-compose : 
     *  api-1 : an ASP.NET Core Web Api based project, using .Net5.0
     *  sqlserver-1 : an SQL server database

- We use Microsoft **Identity** for user Authentication and **JWT** for Authorization
- We use the Repository pattern and thin Controllers, users see DTOs, not Data from the database
- We use **Swagger** and **Postman** to test the API's endpoints
- We use **ApacheJMeter** to test load capacities   => ([https://jmeter.apache.org/](https://jmeter.apache.org/))
- We use **Full Calendar** to display the dynamic calendar  =>   [https://fullcalendar.io/](https://fullcalendar.io/)
- we use **Http requests** (with the javascript's Fetch(uri) method) for the communication between the UI and the Appointment service
- **Concurency conflicts handling** was managed by adding a **RowVersion property** (with a [Timestamp] annotation and a byte[] type) to the ConsultantCalendar class => each time a consultantCalendar is modified, the RowVersion's value is updated, so if 2 users want to book the same ConsultantCalendar entry, once it has been modified by the first one, it is not available for modification by the second one.


- to test concurrency handling: 
     - we need to simulate connection to the application by to different users. One user (test1) is using Google Chrome as browser, the other one (test2) is using Mozilla Firefox.
     - They both log in, then select the same Consultant in the list (ex: consultant 1 = Jessica Wally) and they look at the same schedule (ex: Monday, July 3rd 2023 at 2pm).
     - user Test1 books the appointment first (with success), while user 2 is still looking at the different schedules. In the Database, the ConsultantCalendar gets updated : this schedule is marked as "not available" and the RowVersion is updated. A line is also Created in the Appointment table.
     - Then, when user Test2 clicks on the same appointment just a few seconds later, he gets a message indicating "this schedule is no more available, please choose another one), and he's redirected to the page where he needs to choose the consultant. If he choose the same one, the schedule he was looking for a moment before is no more available (not visible) and indeed he needs to choose another one.
     - This way, we handled concurrent booking of the same schedule.


## 2) Application's unit test report

Unit tests were conducted against all application's endpoints :

![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/b1dbeba8-41b3-499f-a50b-6de6ed2de352)



## 3) Application's load test report

Web Performance and Load test functionality is no more available in Visual Studio (since VS2019).
In order to test the different endpoints of the application, and to do a load test for up to 3000 concurrent users, we used **ApacheJMeter**, as a complement to Swagger and Postman.

Here is the result from the load test using 3000 concurrent users :


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:\Users\Gaetan\AppData\Local\Temp\msohtmlclip1\01\clip.htm">
<link rel=File-List
href="file:///C:\Users\Gaetan\AppData\Local\Temp\msohtmlclip1\01\clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:" ";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-weight:700;}
.xl66
	{font-weight:700;
	border:.5pt solid windowtext;}
.xl67
	{border:.5pt solid windowtext;}
.xl68
	{mso-number-format:Percent;
	border:.5pt solid windowtext;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



THREAD GROUP 1 : GET_Requests |   |   |   |   |   |   |   |   |   |   |  
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
Label | # Samples | Average | Median | 90% Line | 95% Line | 99% Line | Min | Max | Error % | Throughput | Received KB/sec | Sent KB/sec
GET_Appointments | 3000 | 1335 | 1614 | 2137 | 2150 | 2181 | 19 | 2220 | 0,00% | 365,09675 | 2391,31 | 45,64
GET_Appointments_id | 3000 | 1423 | 1619 | 2036 | 2060 | 2080 | 17 | 2102 | 0,00% | 311,59119 | 83,37 | 39,56
GET_api_Consultants | 3000 | 1381 | 1431 | 2013 | 2052 | 2078 | 13 | 2103 | 0,00% | 278,21571 | 118,46 | 35,59
GET_api_Consultant_id | 3000 | 1256 | 1304 | 1945 | 2034 | 2072 | 17 | 2099 | 0,00% | 259,24646 | 57,98 | 33,67
GET_Users/username | 3000 | 1078 | 1070 | 1817 | 1993 | 2061 | 23 | 2102 | 0,00% | 251,13009 | 55,18 | 35,81
  |   |   |   |   |   |   |   |   |   |   |   |  
THREAD   GROUP 2 : CalifornianHealth_flow_testing |   |   |   |   |   |   |   |   |   |  
Label | # Samples | Average | Median | 90% Line | 95% Line | 99% Line | Min | Max | Error % | Throughput | Received KB/sec | Sent KB/sec
POST_api_Users_BearerToken | 3000 | 1187 | 69 | 4319 | 4689 | 4897 | 18 | 4996 | 0,00% | 365,00791 | 359,62 | 88,04
GET_ConsultantCalendars | 3000 | 972 | 68 | 4134 | 4633 | 4882 | 11 | 4974 | 0,00% | 381,92234 | 7384,08 | 349,1



</body>

</html>


**LEGEND :**
* '#' Samples = number of users
* Average = the average time of a set of result (in milliseconds)
* Median =  the time in the middle of a set of result (in milliseconds)
* 90% Line = 90% of the samples took no more than this time (in milliseconds)
* Min = the shortest time for the samples
* Max = the longest time for the samples
* % Error = the percent of requests with erors
* Throughput = number of requests per second.
* Received KB/sec = The throughput measured in received kilobytes per second
* Sent KB/sec = The throughput measured in sent kilobytes per second


***

Here is a detailed example of a load test for 3000 concurrent users for all the GET requests :

### 1- Configuration of the Thread group :
![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/77173c32-0b1c-4db8-89ab-027ec69c2873)

### 2- Configuration of the HTTP Request :
![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/02cc6c35-f2ed-4bcb-8b64-fd76aa596161)

### 3- Test results in an aggregate report :
![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/00e6d548-df90-4604-bb94-dc459998bf23)

### 4- Test results in a Results Tree View :
![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/08c109f0-39a3-4cf3-8c7c-f67dd308060a)
![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/324309c8-fd8b-41fd-a65e-680b28e21999)
![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/2acf886d-ff0a-4a65-8609-68e2007586b3)


***

Here is another example of a load test for 3000 concurrent users, for a GET request that first necessitate the user to be logged in and authorized (through a bearer token) :

### 1- Configuration of the Thread group :
![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/793288fb-fe7a-45ea-8a36-f30516a106f5)

### 2- Configuration of the first HTTP Request :
![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/e864e94a-8759-43e9-b686-092a198e7e34)

### 3- Extract the Bearer token from the body of the Response to the first HTTP Request
![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/8ddc0d6d-46ec-455d-9437-8de48b7c05e0)

![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/dae15498-22e7-4330-9d15-b483320c78cf)

### 4- Configuration of the second HTTP Request :
![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/469bcaea-017a-4b7c-852d-9020853f77b7)

### 5- Add the Bearer token in the Request's Headers :
![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/a89289ea-8cbd-4f94-88dd-8f8c2cd088c9)

### 6- Test results in aggregate reports and Results Tree Views :
![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/52f7f83d-95fe-4c38-92ef-991681c580dc)
![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/232c5887-24c6-4078-a432-7d2bfb29bcdc)
![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/b3320a60-a1eb-410d-9421-6565bbd8604e)
![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/4fdce08a-d1ef-4ebc-9592-c4e78fe6d9b0)
![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/2fd9af6c-1602-4cdc-8885-033ebbc0b57f)
![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/aea6f98c-ecdb-492e-979f-e14fcf7a26b5)
![image](https://github.com/GaetanPascreau/DotNet-Project-8/assets/62143619/124352af-a581-4b75-bff2-4f77660fe79b)
