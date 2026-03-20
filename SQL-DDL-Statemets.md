1. create a table.

CREATE TABLE emp_test1 (
    emp_id      NUMBER(6),
    first_name  VARCHAR2(50),
    last_name   VARCHAR2(50) ,
    email       VARCHAR2(100),
    hire_date   DATE,
    salary      NUMBER(8, 2),
    dept_id     NUMBER(4)
);

<img width="746" height="323" alt="image" src="https://github.com/user-attachments/assets/8d7ccfd3-daa4-490d-9110-6dd6a3452685" />

to see this
desc emp_test1;

<img width="1141" height="312" alt="image" src="https://github.com/user-attachments/assets/b1458ff6-1ad8-40b8-9878-584af23c0bda" />

2. Alter table add column contact number.

alter table emp_test1 add contact_no number(10);

<img width="831" height="107" alt="image" src="https://github.com/user-attachments/assets/f0c326eb-ae45-4a9c-9c67-d060302e0ab6" />
 now desc emp_test1;

<img width="1092" height="338" alt="image" src="https://github.com/user-attachments/assets/7d9e7660-3d3d-4bd1-a780-6cc23a7507b1" />

3. Rename column salary to sal.

alter table emp_test1 rename column salary to sal;

<img width="1118" height="452" alt="image" src="https://github.com/user-attachments/assets/db87d1ee-3c33-452c-95d2-4649fed01ab5" />

4. alter the field sal datatype.

alter table emp_test1 modify sal number(10,2);

<img width="1147" height="652" alt="image" src="https://github.com/user-attachments/assets/1a984f72-357b-435e-a0f2-d1810cfc6ab6" />

5. drop the column email.

alter table emp_test1 drop column email;

<img width="1131" height="412" alt="image" src="https://github.com/user-attachments/assets/8d7135ef-21b1-4179-8df5-a472358f6be2" />

6. insert values into emp_test1 table.

insert into emp_test1 (emp_id,first_name,sal) values(1,'Neha', 90000);

<img width="1125" height="471" alt="image" src="https://github.com/user-attachments/assets/84fd1f41-ba35-482e-aac3-6369bd3890f9" />

7. To insert user defined values at run time.

insert into emp_test1 (emp_id,first_name,sal) values (&emp_id,'&first_name',&sal);

<img width="1142" height="328" alt="image" src="https://github.com/user-attachments/assets/62700a03-accb-48de-8b54-009aa50c3863" />

**To repeat press  / or r**

8. To delete all the records from table.

delete from tablename; you can rollback the data with the command **rollback;** but in only case if you have committ the query first.



9. drop table with all the records.

drop table tablename;
truncate table tablename; (permanent delete no rollback)

**Note:- DDL (Autocommit can't rollback)**
       **DML (commit and rollback)**


10. To create a copy of any table without records.

CREATE TABLE emp_new AS 
SELECT * FROM emp_test WHERE 1=2; or 1=0; because these conditions always false never be true and data will not copied.
or 
CREATE TABLE emp_new AS 
SELECT * FROM emp_test WHERE emp_id is null;


11. To create a copy of any table with records.

CREATE TABLE emp_new AS 
SELECT * FROM emp_test;











