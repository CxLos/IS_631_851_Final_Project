
# Final Project

---

## Drop Tables

```sql
-- Drop Tables if they exist
DROP TABLE IF EXISTS Customers;
DROP TABLE IF EXISTS Movies;
DROP TABLE IF EXISTS Media;
DROP TABLE IF EXISTS Rental_History;
DROP TABLE IF EXISTS Actors;
DROP TABLE IF EXISTS Star_Billings;
```

---

## 1. Create tables using the ERD (Entity Relationship Diagram) (Be sure to include the appropriate data types. Rental date should default to the sysdate). 

### Customers Table

```sql
CREATE TABLE Customers (
    Customer_ID NUMBER(10) PRIMARY KEY,
    Last_Name   VARCHAR2(25) NOT NULL,
    First_Name  VARCHAR2(25) NOT NULL,
    Home_Phone  VARCHAR2(12) NOT NULL,
    Address     VARCHAR2(100) NOT NULL,
    City        VARCHAR2(30) NOT NULL,
    State       VARCHAR2(2) NOT NULL,
    Email       VARCHAR2(25),
    Cell_Phone  VARCHAR2(12)
);

DESC Customers
```

### Describe Customers Output:

![DESC Customers](./screenshots/image1.png)

### Movies Table

```sql
CREATE TABLE Movies (
    Title_ID NUMBER(10) PRIMARY KEY,
    Title VARCHAR2(60) NOT NULL,
    Description VARCHAR2(400) NOT NULL,
    Rating VARCHAR2(4) CHECK (Rating IN ('G', 'PG', 'PG13', 'R')),
    Category VARCHAR2(20)
        CHECK (Category IN ('DRAMA', 'COMEDY', 'ACTION', 'CHILD', 'SCIFI', 'DOCUMENTARY')),
    Release_Date DATE NOT NULL
);

DESC Movies
```

### Describe Movies Output:

![DESC Movies](./screenshots/image2.png)

### Media Table

```sql
CREATE TABLE Media (
    Media_ID NUMBER(10) PRIMARY KEY,
    Format VARCHAR2(3) NOT NULL,
    Title_ID NUMBER(10) NOT NULL,
    CONSTRAINT FK_Media_Movies
        FOREIGN KEY (Title_ID)
        REFERENCES Movies(Title_ID)
);

DESC Media
```

### Describe Media Output:

![DESC Media](./screenshots/image3.png)

### Rental History Table

```sql
CREATE TABLE Rental_History (
    Media_ID NUMBER(10) NOT NULL,
    Rental_Date DATE DEFAULT SYSDATE NOT NULL,
    Customer_ID NUMBER(10) NOT NULL,
    Return_Date DATE,
    CONSTRAINT PK_Rental_History PRIMARY KEY (Media_ID, Rental_Date),
    CONSTRAINT FK_Rental_Media
        FOREIGN KEY (Media_ID)
        REFERENCES Media(Media_ID),
    CONSTRAINT FK_Rental_Customer
        FOREIGN KEY (Customer_ID)
        REFERENCES Customers(Customer_ID)
);

DESC Rental_History
```

### Describe Rental History Output:

![DESC Rental History](./screenshots/image4.png)

### Actors Table

```sql
CREATE TABLE Actors (
    Actor_ID NUMBER(10) PRIMARY KEY,
    Stage_Name VARCHAR2(40) NOT NULL,
    First_Name VARCHAR2(25) NOT NULL,
    Last_Name VARCHAR2(25) NOT NULL,
    Birth_Date DATE NOT NULL
);

DESC Actors
```

### Describe Actors Output:

![DESC Actors](./screenshots/image5.png)

### Star Billings Table

```sql
CREATE TABLE Star_Billings (
    Actor_ID NUMBER(10) NOT NULL,
    Title_ID NUMBER(10) NOT NULL,
    Comments VARCHAR2(40),
    CONSTRAINT PK_Star_Billings PRIMARY KEY (Actor_ID, Title_ID),
    CONSTRAINT FK_Star_Billings_Actors
        FOREIGN KEY (Actor_ID)
        REFERENCES Actors(Actor_ID),
    CONSTRAINT FK_Star_Billings_Movies
        FOREIGN KEY (Title_ID)
        REFERENCES Movies(Title_ID)
);

DESC Star_Billings
```

### Describe Star Billings Output:

![DESC Star Billings](./screenshots/image6.png)

---

## 2. Add the following integrity constraints: 

- Create primary key (PK) and foreign key (FK) constraints as needed per ERD ✅

- Create not null (NN) constraints where necessary as per ERD ✅

- Create check constraint on rating field in movie table to limit rating values to 'G', 'PG', 'R', 'PG13' ✅

- Create check constraint on category field in movie table to limit categories to 'DRAMA', 'COMEDY', 'ACTION', 'CHILD', 'SCIFI', 'DOCUMENTARY' ✅

- Run queries from the data dictionaries for the above constraints. ✅

### Check Constraints

```sql
SELECT table_name,
       search_condition,
       constraint_type,
       constraint_name,
       r_constraint_name
FROM user_constraints
WHERE table_name IN
    ('CUSTOMERS', 'MOVIES', 'MEDIA',
     'RENTAL_HISTORY', 'ACTORS', 'STAR_BILLINGS')
ORDER BY table_name, constraint_type;
```

![Check constraints](./screenshots/image11.png)

### Not Null Columns

```sql
SELECT table_name, column_name, nullable
FROM user_tab_columns
WHERE table_name IN
    ('CUSTOMERS', 'MOVIES', 'MEDIA',
     'RENTAL_HISTORY', 'ACTORS', 'STAR_BILLINGS')
ORDER BY table_name, column_name;
```

![Not Null Columns](./screenshots/image9.png)

---

## 3. Create a view called TITLE_UNAVAIL to show the movie titles and media_id of the media not returned yet. The view should not allow any DML operations. 

- Run a SELECT * for the view (after data has been added in later step) 

```sql
CREATE OR REPLACE VIEW TITLE_UNAVAIL AS

SELECT DISTINCT
    m.Title_ID,
    mv.Title,
    m.Media_ID
FROM Media m
JOIN Movies mv
    ON mv.Title_ID = m.Title_ID
JOIN Rental_History rh
    ON rh.Media_ID = m.Media_ID
WHERE rh.Return_Date IS NULL
WITH READ ONLY;

SELECT * FROM TITLE_UNAVAIL;
```

### TITLE_UNAVAIL Output:

![TITLE_UNAVAIL Output](./screenshots/image21.png)

---

## 4. Create the following sequences to be used for primary key values: 

- Use a sequence to generate PKs for CUSTOMER_ID in CUSTOMERS table 
  - Begin at 101 and increment by 1 ✅

```sql
CREATE SEQUENCE Customers_SEQ
    MINVALUE 1
    MAXVALUE 9999999999
    INCREMENT BY 1
    START WITH 101
    NOCACHE
    NOORDER
    NOCYCLE;
```

- Use a sequence to generate PKs for TITLE_ID in MOVIES table 
  - Begin at 1 and increment by 1 ✅

```sql
CREATE SEQUENCE Movies_SEQ
    MINVALUE 1
    MAXVALUE 9999999999
    INCREMENT BY 1
    START WITH 1
    NOCACHE
    NOORDER
    NOCYCLE;
```

- Use a sequence to generate PKs for MEDIA_ID in MEDIA table 
  - Begin at 92 and increment by 1 ✅

```sql
CREATE SEQUENCE Media_SEQ
    MINVALUE 1
    MAXVALUE 9999999999
    INCREMENT BY 1
    START WITH 92
    NOCACHE
    NOORDER
    NOCYCLE;
```

- Use a sequence to generate PKs for ACTOR_ID in ACTOR table 
  - Begin at 1001 and increment by 1 ✅

```sql
CREATE SEQUENCE Actors_SEQ
    MINVALUE 1
    MAXVALUE 9999999999
    INCREMENT BY 1
    START WITH 1001
    NOCACHE
    NOORDER
    NOCYCLE;
```

- Run queries from the data dictionaries for the above sequences. ✅

```sql
SELECT SEQUENCE_NAME, MIN_VALUE, MAX_VALUE, INCREMENT_BY, LAST_NUMBER
FROM USER_SEQUENCES
WHERE SEQUENCE_NAME IN
    ('CUSTOMERS_SEQ', 'MOVIES_SEQ', 'MEDIA_SEQ', 'ACTORS_SEQ');
```

### Check Sequence Output:

![Check Sequence Output](./screenshots/image12.png)

---

## 5. Add the data to the tables. Be sure to use the sequences for the PKs. 

Run a SELECT * for each table. 

### Inserting into Customers

```sql
INSERT INTO Customers
    (Customer_ID, Last_Name, First_Name, Home_Phone, Address, City, State, Email, Cell_Phone)
VALUES
    (Customers_SEQ.NEXTVAL, 'Palombo', 'John', '716-555-2669', '123 Main St', 'Buffalo', 'NY', 'Palombo@ecc.edu', '716-555-1212');

INSERT INTO Customers
    (Customer_ID, Last_Name, First_Name, Home_Phone, Address, City, State, Email, Cell_Phone)
VALUES
    (Customers_SEQ.NEXTVAL, 'Smith', 'Alice', '716-555-0101', '45 Oak Ave', 'Buffalo', 'NY', 'asmith@example.com', '716-555-0102');

INSERT INTO Customers
    (Customer_ID, Last_Name, First_Name, Home_Phone, Address, City, State, Email, Cell_Phone)
VALUES
    (Customers_SEQ.NEXTVAL, 'Johnson', 'Marcus', '716-555-0201', '200 Pine Rd', 'Cheektowaga', 'NY', 'mj@example.com', '716-555-0202');

INSERT INTO Customers
    (Customer_ID, Last_Name, First_Name, Home_Phone, Address, City, State, Email, Cell_Phone)
VALUES
    (Customers_SEQ.NEXTVAL, 'Garcia', 'Elena', '716-555-0301', '88 Elm St', 'Tonawanda', 'NY', 'egarcia@example.com', '716-555-0302');

INSERT INTO Customers
    (Customer_ID, Last_Name, First_Name, Home_Phone, Address, City, State, Email, Cell_Phone)
VALUES
    (Customers_SEQ.NEXTVAL, 'Brown', 'Daniel', '716-555-0401', '310 Maple Dr', 'Niagara Falls', 'NY', 'dbrown@example.com', '716-555-0402');

INSERT INTO Customers
    (Customer_ID, Last_Name, First_Name, Home_Phone, Address, City, State, Email, Cell_Phone)
VALUES
    (Customers_SEQ.NEXTVAL, 'Lee', 'Sophia', '716-555-0501', '75 Birch Lane', 'Amherst', 'NY', 'slee@example.com', '716-555-0502');

SELECT * FROM Customers
```

### Customer Data

![Data](./screenshots/image13.png)

### Inserting into Movies

```sql
INSERT INTO Movies
    (Title_ID, Title, Description, Rating, Category, Release_Date)
VALUES
    (Movies_SEQ.NEXTVAL, 'Remember the Titans',
     'A newly appointed African-American coach leads a high-school football team toward the state championship.',
     'PG', 'DRAMA', TO_DATE('29-SEP-2000', 'DD-MON-YYYY'));

INSERT INTO Movies
    (Title_ID, Title, Description, Rating, Category, Release_Date)
VALUES
    (Movies_SEQ.NEXTVAL, 'Toy Story',
     'A cowboy toy becomes jealous when a new space-ranger toy arrives and threatens his status.',
     'G', 'CHILD', TO_DATE('22-NOV-1995', 'DD-MON-YYYY'));

INSERT INTO Movies
    (Title_ID, Title, Description, Rating, Category, Release_Date)
VALUES
    (Movies_SEQ.NEXTVAL, 'The Matrix',
     'A computer hacker discovers that reality is a simulation and joins a rebellion against its controllers.',
     'R', 'ACTION', TO_DATE('31-MAR-1999', 'DD-MON-YYYY'));

INSERT INTO Movies
    (Title_ID, Title, Description, Rating, Category, Release_Date)
VALUES
    (Movies_SEQ.NEXTVAL, 'Jurassic Park',
     'A theme park filled with cloned dinosaurs turns into a dangerous fight for survival.',
     'PG13', 'ACTION', TO_DATE('11-JUN-1993', 'DD-MON-YYYY'));

INSERT INTO Movies
    (Title_ID, Title, Description, Rating, Category, Release_Date)
VALUES
    (Movies_SEQ.NEXTVAL, 'The Shawshank Redemption',
     'Two imprisoned men form a lasting friendship while seeking hope and redemption.',
     'R', 'DRAMA', TO_DATE('14-OCT-1994', 'DD-MON-YYYY'));

INSERT INTO Movies
    (Title_ID, Title, Description, Rating, Category, Release_Date)
VALUES
    (Movies_SEQ.NEXTVAL, 'March of the Penguins',
     'A documentary follows emperor penguins during their difficult Antarctic breeding journey.',
     'G', 'DOCUMENTARY', TO_DATE('24-JUN-2005', 'DD-MON-YYYY'));

SELECT * FROM Movies
```

### Movies Data

![Movies Data](./screenshots/image14.png)

### Inserting into Media

```sql
INSERT INTO Media
    (Media_ID, Format, Title_ID)
VALUES
    (Media_SEQ.NEXTVAL, 'DVD', 1);

INSERT INTO Media
    (Media_ID, Format, Title_ID)
VALUES
    (Media_SEQ.NEXTVAL, 'VHS', 1);

INSERT INTO Media
    (Media_ID, Format, Title_ID)
VALUES
    (Media_SEQ.NEXTVAL, 'DVD', 2);

INSERT INTO Media
    (Media_ID, Format, Title_ID)
VALUES
    (Media_SEQ.NEXTVAL, 'VHS', 2);

INSERT INTO Media
    (Media_ID, Format, Title_ID)
VALUES
    (Media_SEQ.NEXTVAL, 'DVD', 3);

INSERT INTO Media
    (Media_ID, Format, Title_ID)
VALUES
    (Media_SEQ.NEXTVAL, 'VHS', 3);

INSERT INTO Media
    (Media_ID, Format, Title_ID)
VALUES
    (Media_SEQ.NEXTVAL, 'DVD', 4);

INSERT INTO Media
    (Media_ID, Format, Title_ID)
VALUES
    (Media_SEQ.NEXTVAL, 'VHS', 4);

INSERT INTO Media
    (Media_ID, Format, Title_ID)
VALUES
    (Media_SEQ.NEXTVAL, 'DVD', 5);

INSERT INTO Media
    (Media_ID, Format, Title_ID)
VALUES
    (Media_SEQ.NEXTVAL, 'VHS', 5);

INSERT INTO Media
    (Media_ID, Format, Title_ID)
VALUES
    (Media_SEQ.NEXTVAL, 'DVD', 6);

INSERT INTO Media
    (Media_ID, Format, Title_ID)
VALUES
    (Media_SEQ.NEXTVAL, 'VHS', 6);

SELECT * FROM Media
```

### Media Data

![Media Data](./screenshots/image15.png)

### Inserting into Rental History

```sql
INSERT INTO Rental_History
    (Media_ID, Rental_Date, Customer_ID, Return_Date)
VALUES
    (92, TO_DATE('19-SEP-2010', 'DD-MON-YYYY'), 101,
     TO_DATE('20-SEP-2010', 'DD-MON-YYYY'));

INSERT INTO Rental_History
    (Media_ID, Rental_Date, Customer_ID, Return_Date)
VALUES
    (93, TO_DATE('21-SEP-2010', 'DD-MON-YYYY'), 102,
     TO_DATE('23-SEP-2010', 'DD-MON-YYYY'));

INSERT INTO Rental_History
    (Media_ID, Rental_Date, Customer_ID, Return_Date)
VALUES
    (92, TO_DATE('25-SEP-2010', 'DD-MON-YYYY'), 103,
     TO_DATE('27-SEP-2010', 'DD-MON-YYYY'));

INSERT INTO Rental_History
    (Media_ID, Rental_Date, Customer_ID, Return_Date)
VALUES
    (93, TO_DATE('28-SEP-2010', 'DD-MON-YYYY'), 104,
     TO_DATE('30-SEP-2010', 'DD-MON-YYYY'));

INSERT INTO Rental_History (Media_ID, Customer_ID, Return_Date)
VALUES (92, 101, NULL);

SELECT * FROM Rental_History
```

### Rental History Data

![Rental History Data](./screenshots/image16.png)

### Inserting into Actors

```sql
INSERT INTO Actors
    (Actor_ID, Stage_Name, First_Name, Last_Name, Birth_Date)
VALUES
    (Actors_SEQ.NEXTVAL, 'Brad Pitt', 'William', 'Pitt',
     TO_DATE('18-DEC-1963', 'DD-MON-YYYY'));

INSERT INTO Actors
    (Actor_ID, Stage_Name, First_Name, Last_Name, Birth_Date)
VALUES
    (Actors_SEQ.NEXTVAL, 'Tom Hanks', 'Thomas', 'Hanks',
     TO_DATE('09-JUL-1956', 'DD-MON-YYYY'));

INSERT INTO Actors
    (Actor_ID, Stage_Name, First_Name, Last_Name, Birth_Date)
VALUES
    (Actors_SEQ.NEXTVAL, 'Julia Roberts', 'Julia', 'Roberts',
     TO_DATE('28-OCT-1967', 'DD-MON-YYYY'));

INSERT INTO Actors
    (Actor_ID, Stage_Name, First_Name, Last_Name, Birth_Date)
VALUES
    (Actors_SEQ.NEXTVAL, 'Denzel Washington', 'Denzel', 'Washington',
     TO_DATE('28-DEC-1954', 'DD-MON-YYYY'));

SELECT * FROM Actors
```

### Actors Data

![Actors Data](./screenshots/image17.png)

### Inserting into Star Billings

```sql
INSERT INTO Star_Billings
    (Actor_ID, Title_ID, Comments)
VALUES
    (1001, 2, 'Romantic Lead');

INSERT INTO Star_Billings
    (Actor_ID, Title_ID, Comments)
VALUES
    (1002, 1, 'Supporting Actor');

INSERT INTO Star_Billings
    (Actor_ID, Title_ID, Comments)
VALUES
    (1003, 3, 'Lead Actress');

INSERT INTO Star_Billings
    (Actor_ID, Title_ID, Comments)
VALUES
    (1004, 4, 'Lead Actor');

SELECT * FROM Star_Billings
```

### Star Billings Data

![Star Billings Data](./screenshots/image18.png)

---

## 6. Create an index on the last_name column of the Customers table. 

Run a query from the data dictionary for indexes showing this index. 

```sql
CREATE INDEX IDX_CUSTOMERS_LAST_NAME
ON Customers (Last_Name);

SELECT i.INDEX_NAME, i.TABLE_NAME, c.COLUMN_NAME
FROM USER_INDEXES i
JOIN USER_IND_COLUMNS c
    ON c.INDEX_NAME = i.INDEX_NAME
WHERE i.INDEX_NAME = 'IDX_CUSTOMERS_LAST_NAME';
```

### Output

![Index](./screenshots/image19.png)

---

## 7. Create a synonym called TU for the TITLE_UNAVAIL view. 

- Run query from the data dictionary for synonyms showing this synonym. 

- Print a SELECT * from the synonym. 

```sql
CREATE SYNONYM TU FOR TITLE_UNAVAIL;

SELECT SYNONYM_NAME, TABLE_NAME
FROM USER_SYNONYMS
WHERE SYNONYM_NAME = 'TU';

SELECT * FROM TU;
```

### Confirm Synonym

![Confirm Synonym](./screenshots/image20.png)

### SELECT * FROM TU;

![SELECT * FROM TU;](./screenshots/image22.png)

---