# Screenshots to Add

Please save the following screenshots to this directory:

## 1. Query Employees with Filtering Result
**Filename:** `02-16-query-employees-filtering.png`
**Description:** Screenshot showing the results of the filtered employee query with salary > 10000, displaying 15 rows with employee details and salaries ordered by salary DESC.

**Expected content:**
- Query results showing employee_id, first_name, last_name, email, hire_date, salary
- 15 rows of data
- Performance metrics: 67ms queue time, 13.749 sec run time, 1.07 KB data scanned

---

## 2. Join Employees with Departments Result
**Filename:** `02-17-query-join-employees-departments.png`
**Description:** Screenshot showing the results of the multi-table join query across employees, departments, locations, and countries.

**Expected content:**
- Query results showing employee_id, first_name, last_name, department_name, city, country_name
- 50 rows of data
- Sample data includes locations like London (UK), Toronto (Canada), Seattle (USA), Munich (Germany), Oxford (UK)
- Performance metrics: 98ms queue time, 26.944 sec run time, 7.91 KB data scanned

---

## 3. Aggregate Query by Department Result
**Filename:** `02-18-query-aggregate-by-department.png`
**Description:** Screenshot showing aggregated salary statistics grouped by department.

**Expected content:**
- Query results showing department_name, employee_count, avg_salary, min_salary, max_salary
- 11 department rows
- Top departments: Shipping (45 employees), Sales (34 employees), Finance (6 employees)
- Performance metrics: 58ms queue time, 11.872 sec run time, 4.16 KB data scanned

---

## How to Add These Screenshots

1. Locate your screenshot files from the Athena query results
2. Rename them according to the filenames above
3. Save them in this directory: `02-query-using-amazon-athena-federated-query/`
4. The README.md file already references these images
5. Commit the images to Git:
   ```bash
   cd "/Users/marcsandrino/Desktop/AWS RDS-S3-Glue-Athena"
   git add 02-query-using-amazon-athena-federated-query/02-16-query-employees-filtering.png
   git add 02-query-using-amazon-athena-federated-query/02-17-query-join-employees-departments.png
   git add 02-query-using-amazon-athena-federated-query/02-18-query-aggregate-by-department.png
   git commit -m "Add query result screenshots for additional sample queries"
   git push origin main
   ```
6. After adding the images, you can delete this SCREENSHOTS_NEEDED.md file

---

**Current Status:** ⏳ Waiting for screenshots to be added
