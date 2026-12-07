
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