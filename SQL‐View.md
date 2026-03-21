## A SQL View is a virtual table created from the result of a SELECT query. It does not store data physically but displays data stored in underlying (original)tables. Views help simplify complex queries, enhance security, and present data in a cleaner, customized format.

EX. 1. Create view emp_view1 as select a.employee_id, a.first_name, a.manager_id,b.first_name as Manager_Name from employees a, employees b where   a.manager_id=b.employee_id;

Select * from emp_view1;

<img width="1146" height="635" alt="image" src="https://github.com/user-attachments/assets/4c83459b-3a58-4c7c-8891-a57e1b8324aa" />

2. CREATE VIEW IT_Staff AS SELECT e.employee_id, e.first_name, d.department_name  FROM employees e inner join departments d  ON e.department_id = d.department_id WHERE d.department_name = 'IT';



<img width="1141" height="456" alt="image" src="https://github.com/user-attachments/assets/150158af-3a2c-4292-8f63-056f60bd9a49" />

Now, instead of writing the WHERE clause every time, you just run:

Select * from IT_Staff;


