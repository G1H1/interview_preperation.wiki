1. GROUP BY and HAVING (Find duplicates)
id is the primary key column for this table. Each row of this table contains an email. The emails will not contain uppercase letters.

![image](https://user-images.githubusercontent.com/27412101/211729087-22a3b619-abb4-4ad6-9309-366d55329fad.png)

    SELECT email, count 
    FROM Person
    GROUP BY email   
    HAVING count( email) > 1

 
