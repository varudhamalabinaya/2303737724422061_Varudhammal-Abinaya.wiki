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
14.






