JOINS query

INNER JOIN: Returns only the rows that have matching values in both tables, eliminating all non-matching records from the result set.

LEFT JOIN (or LEFT OUTER JOIN): Returns all rows from the left table and the matched rows from the right table; if there is no match, it returns NULL for the right table's columns.

RIGHT JOIN (or RIGHT OUTER JOIN): Returns all rows from the right table and the matched rows from the left table; if there is no match, it returns NULL for the left table's columns.

FULL OUTER JOIN (Emulated): Returns all rows when there is a match in one of the tables, combining the results of both a LEFT JOIN and a RIGHT JOIN via the UNION operator to ensure 
records from both sides are captured, whether or not they have a match.

CROSS JOIN: Returns the Cartesian product of the two tables, pairing every row from the first table with every row from the second table, and does not require an ON condition.

SELF JOIN: This is not a distinct join type but a technique where a table is joined to itself to combine records within the same table, often used to compare data or find hierarchical relationships (like "Who referred whom").

LEFT JOIN + SUBQUERY (Pattern): This common pattern first uses a subquery to find a single, aggregated value (like the MAX date or latest record) for each group, and then uses a LEFT JOIN on the main tables 
with both the foreign key and the aggregated value to isolate only that single, specific record.


List of /api/reports endpoints & purpose.

1. /reports/users-with-roles
   Purpose: Fetches a report of all users & the primary role associated with each.

2. /reports/users-with-profiles
   Purpose: Fetches a report listing users & their detailed profile information (phone, city, country) for data quality checks.

3. /reports/roles-right-join
   Purpose: Reports all roles, ensuring even roles without assigned users are accounted for (likely a SQL RIGHT JOIN).

4. /reports/profiles-full-outer
   Purpose: Reports all users & all profile records, linking them where possible to identify missing or orphaned data (likely a SQL FULL OUTER JOIN)

5. /reports/user-role-combos
   Purpose: Lists every unique user-to-role assignment, essential for tracking users with multiple roles.

6. /reports/referrals
   Purpose: Lists every referral event, showing who referred whom & the time of the referral for growth analysis.

7. /reports/test-login
   Purpose: Fetches the log of all the system login events flagged as the "test," including user, IP address, timestamp for auditing/monitoring.
   
   
