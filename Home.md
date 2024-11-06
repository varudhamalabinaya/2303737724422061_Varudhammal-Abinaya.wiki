1.CREATE TABLE People (ID INT PRIMARY KEY, Name VARCHAR(50), Age INT, Occupation VARCHAR(50));

![image](https://github.com/user-attachments/assets/cbfbde41-6430-44a4-a196-8ea8ad187135)
2.INSERT INTO People (ID, Name, Age, Occupation) VALUES (1, 'Tom', 28, 'Engineer'), (2, 'Jerry', 34, 'Designer'), (3, 'Charlie', 22, 'Student'), 
(4, 'Dora', 30, 'Teacher'), 
(5, 'Elisa', 26, 'Architect');
![image](https://github.com/user-attachments/assets/b35232f9-cb94-446f-82aa-9a1d3448004a)
3.SELECT * FROM people;
![image](https://github.com/user-attachments/assets/5deb859b-6578-4bc2-9178-06d500879870)
4.SELECT Name, Occupation FROM people;
![image](https://github.com/user-attachments/assets/c240e949-2f57-45da-a6cf-44de5381ba9b)
5.SELECT * FROM people WHERE Age > 30;
![image](https://github.com/user-attachments/assets/23214f6a-7f63-49b4-8043-cd7ad0dbadb0)
6.SELECT COUNT(*) FROM people;
![image](https://github.com/user-attachments/assets/9cf0337f-3c2e-4b29-b946-2693cd72797c)
7.SELECT * FROM people WHERE Name = 'Alice';
![image](https://github.com/user-attachments/assets/c0100b29-b453-4a03-921e-7c5ca338a074)
8.ALTER TABLE People ADD Email VARCHAR(100);
![image](https://github.com/user-attachments/assets/88841060-0193-4361-be93-eab69b46ea3c)
9.UPDATE People 
SET Email = CASE 
    WHEN ID = 1 THEN 'Tom@example.com' 
    WHEN ID = 2 THEN 'Jerryb@example.com' 
    WHEN ID = 3 THEN 'charlie@example.com' 
    WHEN ID = 4 THEN 'Dora@example.com' 
    WHEN ID = 5 THEN 'Elisa@example.com' 
    ELSE Email 
END
WHERE ID IN (1, 2, 3, 4, 5);
![image](https://github.com/user-attachments/assets/f3d75cb0-d104-47b7-ac63-12d50b2cc716)
10.ALTER TABLE People RENAME COLUMN Name TO FullName;
![image](https://github.com/user-attachments/assets/440ccf49-f355-4488-acfa-2c400d1a6ef4)
11.SELECT DISTINCT FullName, Occupation FROM People;
![image](https://github.com/user-attachments/assets/0544ac3f-4f90-4b1e-b3c5-fbddb222a749)
12.DELETE FROM People WHERE ID = 3;
![image](https://github.com/user-attachments/assets/90bd0fc3-99f5-4e9b-9534-81ae5bebacd7)
13.DELETE FROM People WHERE ID IN (2, 4);
![image](https://github.com/user-attachments/assets/88ab467b-6ff1-4be6-9a59-9dccecd6c6b3)
14.ALTER TABLE People DROP COLUMN Email;
![image](https://github.com/user-attachments/assets/4c110b5f-e162-42cb-8dd9-37f118f3ef63)
15.INSERT INTO People (ID, FullName, Age, Occupation) VALUES (2, 'Jack', 34, 'Designer'),(6, 'Grace', 22, 'Student'),(7, 'Frank', 30, 'Teacher');
![image](https://github.com/user-attachments/assets/eb3255db-1c0e-4bc9-9ba5-76a2f9625f1e)
16. SELECT * FROM People ORDER BY ID;
![image](https://github.com/user-attachments/assets/c71a822e-15a5-45c4-a7eb-4c497facb44a)
17.SELECT * FROM People ORDER BY ID DESC;
![image](https://github.com/user-attachments/assets/8e872edf-25a2-41f0-a10a-2088546b8f60)
18.UPDATE People SET Age = 27 WHERE FullName = 'Elisa';
![image](https://github.com/user-attachments/assets/e1a7f8ac-913e-4433-83da-95cb1a8166ad)
19.SELECT Age, COUNT(*) AS Count FROM People GROUP BY Age;
![image](https://github.com/user-attachments/assets/9a02d971-b69d-4723-85d8-a6e94822100b)
20.SELECT Occupation, COUNT(*) AS Count FROM People GROUP BY Occupation;
![image](https://github.com/user-attachments/assets/c5fb8823-b9ba-4d99-9f47-88eb49132094)
21.SELECT Occupation, COUNT(*) AS Count FROM People GROUP BY Occupation HAVING COUNT(*) > 1;
![image](https://github.com/user-attachments/assets/8ddb2d54-69e1-4526-8a30-05972baed04e)
22.SELECT * FROM People ORDER BY Age ASC;
![image](https://github.com/user-attachments/assets/bd4b2c2b-66d0-4f18-8859-b18a4154c9d4)
23.SELECT * FROM People ORDER BY Occupation, Age;
![image](https://github.com/user-attachments/assets/bd4b2c2b-66d0-4f18-8859-b18a4154c9d4)
24.ALTER TABLE People ADD  Age Check CHECK (Age >= 18);
![image](https://github.com/user-attachments/assets/00385c5c-b302-4c86-a2e0-70e7e06b93f7)
25.SHOW COLUMNS FROM People;
![image](https://github.com/user-attachments/assets/0acf0e71-2690-43e3-b9a3-a3fc83559bea)
26.ALTER TABLE People DROP COLUMN AgeCheck;
![image](https://github.com/user-attachments/assets/9b632f53-45fa-437d-b397-a612097c0c99)
27.INSERT INTO People (ID, FullName, Age, Occupation) VALUES  (3, 'Aile', 29, 'Scientist'),(4, 'Bob', 32, 'Writer'),(8, 'Catherine', 27, 'Manager'),(9, 'David', 40, 'Consultant'),(10, 'abi', 25, 'Designer');
![image](https://github.com/user-attachments/assets/f284ccd8-acb3-41b6-be4c-2dd50aa7b028)
28.SELECT * FROM People WHERE Occupation = 'Designer';
![image](https://github.com/user-attachments/assets/15a4e95a-6a79-4d06-b484-f606c6eaf6a0)
29.DELETE FROM People WHERE Occupation = 'Designer';
![image](https://github.com/user-attachments/assets/aaaf73e7-4a6d-419b-a95c-10b5e1e51796)
30.DELETE FROM People WHERE ID IN (7, 9);
![image](https://github.com/user-attachments/assets/caa21039-fb35-4670-933b-2a34f7384be9)
31.SELECT Occupation, AVG(Age) AS AverageAge FROM People GROUP BY Occupation;
![image](https://github.com/user-attachments/assets/1c59ae84-24a9-4442-ba7d-e376adc745c4)
32.SELECT DISTINCT Occupation FROM People;
![image](https://github.com/user-attachments/assets/846f2df8-4683-4ef1-86b1-72ce4dbb6fff)
33.SELECT *  FROM People WHERE Occupation IN ('Engineer', 'Writer');
![image](https://github.com/user-attachments/assets/af571279-66b3-4080-b731-e22c36ff4195)
34.SELECT *  FROM People LIMIT 3;
![image](https://github.com/user-attachments/assets/edb18c3a-bcfa-479a-8666-974f412d8c97)
35.SELECT p.ID,p.FullName,p.Age,p.Occupation, d.Location, d.Salary FROM People p RIGHT JOIN Details d ON p.ID = d.ID;
![image](https://github.com/user-attachments/assets/b9cf40b2-dfda-42c9-8681-9cf4c213fa16)
36.SELECT FullName, Age FROM People WHERE Age > (SELECT AVG(Age) FROM People);
![image](https://github.com/user-attachments/assets/fba3bc3b-b1c3-47e4-8857-1ee2c396f94a)
37.SELECT FullName, Age, (SELECT AVG(Age) FROM People) AS AverageAge FROM People;
![image](https://github.com/user-attachments/assets/a1ea2c21-7f88-4880-8a42-2cbf785c55b7)
38.SELECT FullName, Age,
    CASE 
        WHEN Age < 25 THEN 'Young'
        WHEN Age BETWEEN 25 AND 30 THEN 'Adult'
        ELSE 'Senior'
    END AS AgeCategory
FROM People;
![image](https://github.com/user-attachments/assets/c46cd14d-e392-4979-b625-3e3e27b9d37d)
39.SELECT name
FROM sqlite_master
WHERE type = 'table';

![image](https://github.com/user-attachments/assets/9ff7a289-70b0-4073-a10c-1deef9b29333)
40.CREATE TABLE Details (
    ID INTEGER PRIMARY KEY,
    Location TEXT,
    Salary INTEGER
);
![image](https://github.com/user-attachments/assets/35ffd002-b936-4acd-98e7-1d0a72adcb46)



























