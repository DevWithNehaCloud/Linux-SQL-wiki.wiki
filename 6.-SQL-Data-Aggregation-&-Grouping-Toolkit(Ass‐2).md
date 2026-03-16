1.	Count the total number of employees.

        Select count(*) from employees;

        Or select count(employee_id) from employees;

2.	Get the average salary of all employees.

        Select avg(salary) from employees;

3.	Find the maximum salary in the company.

         Select max(salary) from employees;


4.	Get the minimum salary in department 80.

         select min(salary) from employees where department_id=80;


5.	Get total salary paid by each departments.

         Select department_id, sum(salary) as Total_Salary from employees group by department_id;

6.	Find number of employees per job title.

         Select job_id,count(*) from employees group by job_id;


7.	Get average salary per department.

         Select department_id, avg(salary) from employees group by department_id;

8.	Show departments with more than 5 employees.

         Select department_id, count(employee_id) from employees group by department_id having count(employee_id)>5;



9.	Count how many managers exist.

        Select count(distinct manager_id) as total_manager from employees;
        Note – count(*) includes null count(field_name) exclude null
        Output- 18

        select distinct manager_id from employees;
        Output- 19 (including null )



10.	Get average commission percentage (excluding NULLs).


        Select avg(commission_pct) as Average_Commission_Percentage from employees;
        Note- Avg function by default ignore Nulls.


11.	Find job ID with highest average salary.

        SELECT job_id, AVG(salary) AS average_salary
        FROM employees
        GROUP BY job_id
        ORDER BY average_salary DESC;


12.	Show job IDs with more than 3 employees.

        Select job_id, count(employee_id) from employees group by job_id having count(employee_id)>3;




13.	Display department-wise minimum and maximum salaries.


        Select department_id ,min(salary), max(salary) from employees group by department_id;


14.	List the total number of departments.


        Select count(department_id) from departments;

        Note- will show unique department not duplicate values of department(count one department only one time)


15.	Find department with highest total salary paid.

        Select department_id, salary from employees where salary=(select max(salary) from employees);

        select department_id,sum(salary) from employees group by department_id order by sum(salary) desc;




16.	Get number of employees hired each year.

        select extract(year from hire_date) as hire_year,count(employee_id) from employees group by hire_year;


17.	List departments where average salary > 5000.


        Select department_id,round(avg(salary)) from employees  group by department_id having avg(salary)>5000;



18.	Count employees with and without managers.


        Select count(employee_id) from employees where manager_id is not null or  manager_id is null;
        Select count(employee_id) from employees where manager_id is null;

        select count(manager_id) as with_manager ,count(*) as total_manager,count(*)-count(manager_id) as without_manager from employees;





19.	Find number of employees hired in each month.

        select extract(month from hire_date) as hire_month,count(employee_id) from employees group by hire_month;




20.	Show employee count grouped by first letter of their last name.


        Select substr(last_name,1,1) as firstletter_lastname, count(employee_id) from hr.employees group by firstletter_lastname;


21.	Which employee has been working for how many years?


        select hire_date, extract (year from sysdate)- extract(year from hire_date) from employees;



22.	Which employee has been working for 10 years or more?


        Same query but with condition >=10 

   select employee_id,first_name,salary, hire_date, extract (year from sysdate)- extract(year from hire_date)as No_of_year from hr.employees where               extract (year from sysdate)- extract(year from hire_date)>=10;

         

23.	Which employee's name is repeated more than once?

       select first_name,count(*) from employees group by first_name having count(*)>1;

24.	 count distinct first name which is not repeated


         select count(distinct(first_name)) from hr.employees ; (it wll ignore null)


25.	show the details of the employee with highest salary


        select * from employees where salary=(select max(salary) from employees);

select sysdate from dual;
select last_day(sysdate) from dual;



