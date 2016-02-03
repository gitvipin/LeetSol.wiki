The following query is derived from the discussion at https://lagunita.stanford.edu/courses/DB/SQL/SelfPaced/courseware/ch-sql/seq-vid-table_variables_and_set_operators/ @ 3:20

select E.Name
from Employee E , Employee M
where E.ManagerId = M.Id and E.Salary > M.Salary

and it seems to give the fastest result so far. 

