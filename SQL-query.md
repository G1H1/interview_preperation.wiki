### 1. GROUP BY and HAVING (Find duplicates)
id is the primary key column for this table. Each row of this table contains an email. The emails will not contain uppercase letters.

![image](https://user-images.githubusercontent.com/27412101/211729087-22a3b619-abb4-4ad6-9309-366d55329fad.png)

    SELECT email, count 
    FROM Person
    GROUP BY email   
    HAVING count( email) > 1

### 2. Different Types of SQL JOINs
Here are the different types of the JOINs in SQL:
_(INNER) JOIN: Returns records that have matching values in both tables_
_LEFT (OUTER) JOIN: Returns all records from the left table, and the matched records from the right table_
_RIGHT (OUTER) JOIN: Returns all records from the right table, and the matched records from the left table_
_FULL (OUTER) JOIN: Returns all records when there is a match in either left or right table_

![image](https://user-images.githubusercontent.com/27412101/211739781-8bbd7397-89cd-4f9b-857b-0d7e8312c1f9.png)

### 3. Join problem 
![image](https://user-images.githubusercontent.com/27412101/211741563-a2e851ea-d18b-4993-9ac3-259ff2aca412.png)

`     SELECT Customers.name As Customers `
     `FROM Customers `
     `LEFT JOIN Orders ON  Customers.id = Orders.customerId `
     `WHERE Orders.customerId is null;` 

### 4. Department Highest Salary form two tables (Sub query )

![image](https://user-images.githubusercontent.com/27412101/212450892-134808dd-8250-4e3f-aa8a-bd15288b8493.png)

    SELECT d.name As Department, e.name As Employee, e.salary As Salary
    FROM Employee e, Department d
    WHERE e.departmentId = d.id AND 
    e.salary = (SELECT MAX(e1.salary) FROM Employee e1 WHERE e1.departmentId = d.id)


### 5. N:N table designing 

T1: Author {Id, name , description}
T2: Book (Id, name , details }

An author can write multiple books and A Book can have multiple authors 
so its n:n relationship how to design this relationship in DBMS table 

Answer: In DBMS, you cannot directly implement n:n i.e. many to many relationship that needs to be converted to 1:n by introducing 3rd table called Join table (Mapping/ Junction table)

Database schema:

|Table name | Colum                         | Role          |
|-----------|-------------------------------|---------------|
|Author     |id(PK)                         | Master table  |
|Book       | id(PK)                        | Maseter table |
|Author_Book | author_id(FK) , book_id (FK) | Join table    |


The table acts as a pure Bridge Table. Its only job is to map IDs to IDs.
Column 1: author_id (Points to Author)
Column 2: book_id (Points to Book)

 1. Create the Author table

`CREATE TABLE Author (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    detail TEXT
);`

 2. Create the Book table

`CREATE TABLE Book (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    description TEXT
);`

3. Create the Junction Table to handle the n:n relationship

`CREATE TABLE Author_Book (
    author_id INT,
    book_id INT,
    PRIMARY KEY (author_id, book_id), -- Composite Primary Key
    FOREIGN KEY (author_id) REFERENCES Author(id) ON DELETE CASCADE,
    FOREIGN KEY (book_id) REFERENCES Book(id) ON DELETE CASCADE
);`


In SpringBoot 

`@Entity
public class Author {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private String detail;

    @ManyToMany(cascade = {CascadeType.PERSIST, CascadeType.MERGE})
    @JoinTable(
        name = "Author_Book", // The name of the Junction Table
        joinColumns = @JoinColumn(name = "author_id"), // Column for Author
        inverseJoinColumns = @JoinColumn(name = "book_id") // Column for Book
    )
    private List<Book> books = new ArrayList<>();

    // Getters and Setters
}`

`@Entity
public class Book {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private String description;

    @ManyToMany(mappedBy = "books") // Refers to the 'books' field in Author class
    private List<Author> authors = new ArrayList<>();

    // Getters and Setters
}`

### # 4.  What is pagination in DBMS 
In DBMS (Database Management Systems), pagination refers to the process of dividing large query results into smaller, manageable chunks (pages) instead of retrieving everything at once. This is especially important when dealing with huge datasets, as it improves performance and user experience. **LIMIT and OFFSET **

 -- Page 1 (records 1–10) 

`SELECT * FROM Employees ORDER BY EmployeeID LIMIT 10 OFFSET 0; `

-- Page 2 (records 11–20) 

`SELECT * FROM Employees ORDER BY EmployeeID LIMIT 10 OFFSET 10;` 

-- Page 3 (records 21–30) 

`SELECT * FROM Employees ORDER BY EmployeeID LIMIT 10 OFFSET 20;`