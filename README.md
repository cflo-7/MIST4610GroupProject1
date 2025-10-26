Team 7 MIST4610 Project 1


Team Members:

Jake Rubenstein | Jacob.Rubenstein@uga.edu | [jakerubenstein27](https://github.com/jakerubenstein27)

Kaveri Channappa | Kaveri.Channappa@uga.edu | [kaverichannappa](https://github.com/kaverichannappa)

Gus Novak | jan82663@uga.edu | [GusNovak22](https://github.com/GusNovak22)

Caden Floyd | cadenfloyd7@uga.edu | [cflo-7](https://github.com/cflo-7)



Data Model Explanation: 

This database models core operational aspects of the Terry College of Business at UGA. Firstly, the Students table represents all individuals enrolled within Terry and includes key information such as their #81 number, name, date of birth, and declared major. Students are enrolled in multiple courses throughout their time in Terry, represented by a many to many relationship with the table Courses. This relationship is implemented through the associative entity Schedule. 

The Courses table records attributes such as a unique identifier, a course code (ie MIST 4610), a course name, and the classroom the course is taught in. The one to many relationship between Rooms and Courses indicates that each room can accommodate several different Courses during an academic year. The table Rooms includes information such as the room name, the building it is located in, and the capacity. 

The Professors table includes a unique identifier, academic title, and what major they teach. Professors can teach many students and a Student can have many professors at a given time frame. The associative entity Relationship helps to model this relationship. A professor may also serve as the department head, represented by a one to one recursive relationship within the Professors table. 

The Departments table represents individual majors within Terry such as Finance, Management Information Systems, etc. Each department has many Professors assigned to it which establishes a one to many relationship between the two. The Departments table stores the office location, name, and unique identifier. 

The Staff table represents individuals employed within Terry who do not serve in a traditional academic role, but are responsible for functions such as administration and operations. Staff are linked to their respective department by a one to many relationship between Staff and Departments, the Departments table represents majors as well as other functions within the Terry College. 

The table Cafe Items represents the newly renovated Dunkin/Newk’s Eatery, which defines food and beverage offerings as well as their respective name and prices. Students and other customers can place food orders, which are recorded in the Orders tables. The relationship between Orders and Cafe Items is a many-to-many, implemented through the OrderDetails table. This associative entity specifies which items are included in each order as well as the calculation of the total order value. 

This database ensures that academic operations, student services, and managerial functions can be effectively tracked and analyzed. 

Data Dictionary: 

<img width="618" height="326" alt="image" src="https://github.com/user-attachments/assets/9a464c3f-a00f-4752-bf21-f231853b98f9" />
<img width="619" height="363" alt="image" src="https://github.com/user-attachments/assets/0385a7c0-19c1-40d4-afad-7d9e41ee6ae2" />
<img width="615" height="522" alt="image" src="https://github.com/user-attachments/assets/8975c8b3-d2a3-4e0d-a8de-090b6f62ae0d" />
<img width="639" height="465" alt="image" src="https://github.com/user-attachments/assets/1d35095f-eed0-4a16-b717-35bfd3d6158e" />
<img width="614" height="283" alt="image" src="https://github.com/user-attachments/assets/d251729c-96d2-4cb6-806b-9e59d271061b" />
<img width="622" height="579" alt="image" src="https://github.com/user-attachments/assets/54bfa9ae-8867-4ac5-baa4-c25f7d26ff5f" />
<img width="616" height="268" alt="image" src="https://github.com/user-attachments/assets/2387c0f4-ccbb-42c4-9765-c72d5884bde3" /> 

Data Model: 


<img width="850" height="588" alt="Screenshot 2025-10-26 at 11 54 19 AM" src="https://github.com/user-attachments/assets/d5b19b31-cdc5-4331-addb-d96035f73129" />


Queries: 

#1 SELECT ItemID, Item, Price 
FROM Cafe_Items
WHERE Price < (SELECT AVG(Price) FROM Cafe_Items);


<img width="667" height="663" alt="Screenshot 2025-10-26 at 12 00 51 PM" src="https://github.com/user-attachments/assets/7cac7f7d-c020-48c2-be18-c2e92caee4ba" />


Question: Which cafe items are priced below the average price for the whole menu?

Explanation: This query finds all cafe items that are priced below the average menu price. It helps identify which items are cheaper than most, useful for conducting an analysis and making decisions regarding pricing. 


#2 SELECT CourseName, COUNT(Students.StudentID) AS NumberOfStudents
FROM Students
JOIN Schedule on Students.StudentID = Schedule.StudentID
JOIN Courses ON Schedule.CourseID = Courses.CourseID
GROUP BY CourseName
ORDER BY NumberOfStudents DESC;


<img width="602" height="772" alt="Screenshot 2025-10-26 at 12 01 32 PM" src="https://github.com/user-attachments/assets/aaf0a2f3-b8e9-48c9-8102-be96ff559957" />


Question: How many students are enrolled in each course offered at Terry? 

Explanation: This query lists all courses offered and counts how many students are enrolled in each one. It joins the Students_has_Courses table with the Courses table, groups results by course name and sorts them by enrollment count from highest to lowest. The business value is that this query helps identify popular courses with high enrollment and spot under-enrolled courses that might need promotion. It also helps make data-informed decisions about scheduling, resource allocation, and faculty assignments.


#3 SELECT DeptName, COUNT(StudentID) AS NumOfStudents
FROM Students
JOIN Departments on Students.StudentMajor = Departments.DepartmentID
GROUP BY DeptName
ORDER BY NumOfStudents DESC;


<img width="690" height="348" alt="Screenshot 2025-10-26 at 12 01 52 PM" src="https://github.com/user-attachments/assets/cf5da228-a333-4d77-b97a-593c55783b44" />


Question: How popular is each major among the students at Terry? 

Explanation: This query counts how many students are enrolled in each major within Terry College. It groups students by their declared major and orders the results from most to least common to show which academic programs have the highest enrollment. The results reveal which majors are most popular among students, helping administrators allocate more funding, faculty, and classroom resources to high-demand programs. It also helps highlight less popular majors that could benefit from promotional efforts or curriculum adjustments, supporting program development.

#4 SELECT StudentID, firstname, lastname
FROM Students
WHERE NOT EXISTS
(SELECT * FROM Schedule WHERE Schedule.StudentID = Students.StudentID);


<img width="770" height="245" alt="Screenshot 2025-10-26 at 12 02 12 PM" src="https://github.com/user-attachments/assets/b1fe094b-9174-4e95-8d63-e37696dccb4b" />


Question: Which students are not enrolled in any classes? 

Explanation: This query retrieves all students who don’t appear in the Schedule table, meaning they are not currently enrolled in any course. This helps administrators quickly identify inactive or at-risk students who might need academic advising, registration reminders, or outreach. 


#5 SELECT DeptName, CONCAT(Professors.FNAME, ' ', Professors.LNAME) AS ProfessorName, COUNT(DISTINCT StudentID) AS NumOfStudents
	FROM Professors
	JOIN Departments ON Professors.DepartmentID = Departments.DepartmentID
	JOIN Relationship ON Relationship.ProfessorID = Professors.ProfessorID
	GROUP BY DeptName, ProfessorName
	ORDER BY DeptName, NumOfStudents DESC;


<img width="1070" height="774" alt="Screenshot 2025-10-26 at 12 02 35 PM" src="https://github.com/user-attachments/assets/e690cfcb-fcdc-4b1f-9cbb-43e5ce70852c" />


Question: How many students does each professor teach? 

Explanation: This query lists each professor along with their department and the total number of students they teach. It joins the Professors, Departments, and Students_has_Professors tables, counts unique students per professor, and orders by department and student count to highlight which professors have the highest teaching loads. The results help department leaders identify faculty members that are teaching the most students, providing insight into workload distribution across departments. This information supports decisions about course scheduling and teaching assistant assignments.


#6 SELECT Item, COUNT(Cafe_Items.ItemID) AS TimesSold, SUM(Price) AS TotalRevenue
FROM Cafe_Items
JOIN OrderDetails ON Cafe_Items.ItemID = OrderDetails.ItemID
JOIN Orders ON OrderDetails.OrderID = Orders.OrderID
GROUP BY Item
ORDER BY TimesSold DESC;


<img width="721" height="773" alt="Screenshot 2025-10-26 at 12 02 51 PM" src="https://github.com/user-attachments/assets/a246bce5-591f-4fa4-91ee-110bb194364b" />


Question: How popular are the individual items sold at the cafe?

Explanation: This query calculates how many times each item was sold and the total revenue generated from it. It groups results by item name and orders them by the number of items sold, showing which items are the most and least popular. This insight helps Terry College cafe managers understand which menu items perform best and which underperform. High-selling items can guide inventory and pricing strategies, while low-selling items might be replaced. This data helps support menu optimization and cost control within the cafe’s operations.


#7 SELECT CONCAT(Students.firstname, ' ', Students.lastname) AS StudentName, CONCAT(FNAME,' ',LNAME) AS ProfessorName FROM Students
JOIN Relationship ON Students.StudentID = Relationship.StudentID
JOIN Professors ON Relationship.ProfessorID = Professors.ProfessorID;


<img width="1080" height="755" alt="Screenshot 2025-10-26 at 12 03 10 PM" src="https://github.com/user-attachments/assets/54918d32-2d44-4bc6-89f9-478d4904bcc0" />


Question: Which professor teaches each individual student?

Explanation: This SQL query retrieves a list of students along with their corresponding professors. It first joins the Students table with the Relationship table using the StudentID field to match each student to their relationships. Then, it joins the result with the Professors table using the ProfessorID field to find the professor linked to each relationship. For every matching pair, it combines each student’s first and last name into a single value labeled StudentName and each professor’s first and last name into ProfessorName. The final output displays one row per student–professor relationship, showing who is connected to whom. This query is relevant because knowing the relationships between students and professors can allow management to address issues that arise in personal relationships or if there are logistical issues with academic honesty.


#8 SELECT boss.ProfessorID, DeptName, CONCAT(boss.FNAME, ' ', boss.LNAME) as DeptHeadName, COUNT(emp.ProfessorID) as SubordinateCount 
FROM Professors boss, Professors emp, Departments
where boss.ProfessorID = emp.ReportsTo
and Departments.DepartmentID = boss.DepartmentID
GROUP BY boss.ProfessorID, DeptName, DeptHeadName;


<img width="1114" height="325" alt="Screenshot 2025-10-26 at 12 03 36 PM" src="https://github.com/user-attachments/assets/2353e659-579b-4a28-882a-82c1c1fcd5d4" />


Question: How many employees is each department head over?

Explanation: This query finds how many subordinates each department head is the boss of. It creates 2 copies of the Professor table, one called boss and one called emp. The query returns the ProfessorID of the department head, the name of the department head, the department, and how many subordinates each department head is the boss of for each of the department heads. This could be useful to look at how many people work for each department as well as the span of management of the department heads. It could give an idea of how the department is being run and how efficient the management is. 


#9 SELECT FNAME, LNAME, Title, COUNT(Students.StudentID) AS TotalStudents
FROM Professors
JOIN Relationship ON Professors.ProfessorID = Relationship.ProfessorID
JOIN Students ON Relationship.StudentID = Students.StudentID
WHERE Title REGEXP "Lecturer | Professor"
GROUP BY FNAME, LNAME, Title
HAVING TotalStudents > 10;


<img width="626" height="317" alt="Screenshot 2025-10-26 at 12 04 26 PM" src="https://github.com/user-attachments/assets/f818e2e7-5907-4707-b440-d6beda24bd88" />


Question: Which professors or lecturers teach a substantial amount of students? 

Explanation: This query starts from the Professors table, joins Relationship to find which students are linked to each professor, and then joins Students so the student rows are available for counting. The select lists each professor’s first and last name and title, and computes count(studentID) to produce a TotalStudents value for each professor. The where clause applies a regular-expression filter regexp “Lecturer | Professor” to keep only rows whose Title matches either “Lecturer” or “Professor”. Because the query uses aggregation, The group by clause groups all student rows for a given professor/title so the count is computed per professor. The having clause then filters those groups to return only professors who have more than ten associated students. The final result is one row per qualifying professor showing their name, title, and the number of students This query is relevant from a managerial perspective to understand what professors have larger class sizes and therefore should be monitored to ensure students are getting proper care and attention.

#10 SELECT Students.StudentID, firstname, lastname, SUM(TotalPrice) AS TotalValue
FROM Students
JOIN Orders ON Students.StudentID = Orders.StudentID
GROUP BY Students.StudentID, firstname, lastname
ORDER BY TotalValue DESC;


<img width="711" height="772" alt="Screenshot 2025-10-26 at 12 03 54 PM" src="https://github.com/user-attachments/assets/3a87288a-dfcc-453f-bdbf-4a7005ba0537" />


Question: How much has each student spent at the cafe? 

Explanation: This query returns the total amount that a specific student has ordered from the cafe ordering it from most money spent to least. This could tell the cafe which students are giving it the most business and which students don’t spend much. They could use this information to make decisions on how and who they need to target and put more effort into to achieve more sales.

Query Matrix 


<img width="640" height="606" alt="Screenshot 2025-10-26 at 12 15 55 PM" src="https://github.com/user-attachments/assets/f2a8e7dd-5414-4c02-8194-540574a56223" />
