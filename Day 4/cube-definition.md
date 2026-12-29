# Day 4 cube definition

| Item | Definition |
|---|---|
| Grain | One row in fact_enrollment represents one student enrolled in one course during one academic term. |
| Dimensions and levels | **Date:** academic year → semester → term start date. **Course:** department → course. **Student:** campus → programme → student. |
| Measure | `enrollment_count`, set to 1 for each fact row. |
| Additivity | `enrollment_count` is additive across the date, course and student dimensions, so its values can be summed for totals. Distinct student count is non-additive: recalculate `COUNT(DISTINCT student_key)` at each grouping rather than adding subgroup counts. |
| Aggregation | `SUM(enrollment_count)` grouped with `ROLLUP (academic_year, semester)` returns semester totals, each academic-year subtotal and the grand total. The query and seven-row result are in `rollup.txt`. |
