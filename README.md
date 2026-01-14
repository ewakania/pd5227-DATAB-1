# pd5227-DATAB-1

**Schema (MySQL v5.7)**

    CREATE TABLE patients (
      id INT PRIMARY KEY,
      name VARCHAR(255),
      date_of_birth DATE,
      email VARCHAR (255),
      phone_number VARCHAR(50),
      weight DECIMAL(5,2), 
      height INT
      );
      
    INSERT INTO patients (id, name, date_of_birth, email, phone_number, weight, height) VALUES (1, 'John Doe', '1985-06-15', 'john.doe@gmail.com', '1234567890', 72.50, 180);

---

**Query #1**

    SELECT * 
    FROM patients;

| id  | name     | date_of_birth | email              | phone_number | weight | height |
| --- | -------- | ------------- | ------------------ | ------------ | ------ | ------ |
| 1   | John Doe | 1985-06-15    | john.doe@gmail.com | 1234567890   | 72.5   | 180    |

---
**Query #2**

    
    
    SELECT * 
    FROM patients
    WHERE weight > 65;

| id  | name     | date_of_birth | email              | phone_number | weight | height |
| --- | -------- | ------------- | ------------------ | ------------ | ------ | ------ |
| 1   | John Doe | 1985-06-15    | john.doe@gmail.com | 1234567890   | 72.5   | 180    |

---
**Query #3**

    
    
    SELECT *
    FROM patients
    ORDER BY height DESC;

| id  | name     | date_of_birth | email              | phone_number | weight | height |
| --- | -------- | ------------- | ------------------ | ------------ | ------ | ------ |
| 1   | John Doe | 1985-06-15    | john.doe@gmail.com | 1234567890   | 72.5   | 180    |

---

[View on DB Fiddle](https://www.db-fiddle.com/f/m2m7CyydzDRguYgs1qJaYM/1)
