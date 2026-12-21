# Problem-Set-3-Econ_3916_PS3
The Number Nobody Can Reproduce

ECON 3916 Applied Data Analytics, Problem Set 3

Overview

This project examines how routine query and modeling choices can change a reported business metric. It uses simulated customer and order data (3,000 customers, 20,490 orders, seed 42) in Python and DuckDB.

Key findings

1. A join inflated average revenue by 53%

West region	Rows	Average revenue
One row per customer (correct)	2,236	$818.49
After joining to orders	15,170	$1,251.48

The join repeats each customer once per order, giving frequent buyers more weight. A customer_grain check flags this fan-out.

2. Missing regions silently dropped customers

After setting 15% of regions to NULL, region != 'West' returned 658 rows, while region IS DISTINCT FROM 'West' returned 1,108. The first filter omitted 450 customers with unknown region. A window function added regional averages while keeping all 3,000 rows.

3. The choice of controls changed the causal estimate

Estimate of programme effect (true value: 10.00)	Result
Naive difference	195.22
Adjusted for account size	8.39
Also adjusted for support tickets	-39.23

Account size confounds the comparison. Support tickets are affected by both the programme and revenue, so controlling for them biases the estimate.

Recommendations
Confirm the grain of a table before aggregating.
Decide explicitly how to treat NULL values in filters.
Do not control for variables that the programme or the outcome affects.

Recommendations
Confirm the grain of a table before aggregating.
Decide explicitly how to treat NULL values in filters.
Do not control for variables that the programme or the outcome affects.
