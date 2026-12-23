# 

Welcome back to our deep dive into SQL window functions! In the first part of our series, we compared window functions with the `GROUP BY` clause, showcasing how window functions provide more flexibility and power in your queries. The second part focused on ranking and ordered usages. This third installment will explore how to replicate certain 'MS Excel'-like functionalities using `LAG`, `LEAD`, `FIRST_VALUE`, `LAST_VALUE`, and `NTH_VALUE`.

These advanced window functions allow you to perform complex calculations and analyses directly within SQL, significantly improving the efficiency of your processes and unlocking new dimensions of business value from your data.

## LAG and LEAD

### LAG: Accessing Prior Rows

The `LAG` function allows you to access the value from a previous row within the same result set. This is especially useful in time-series data where comparing the current row to the previous one helps in analysis, such as calculating the difference in metrics over time.

#### Example: Calculating Daily Changes

```sql

SELECT

date,

sales,

LAG(sales, 1) OVER (ORDER BY date) AS previous_sales,

sales - LAG(sales, 1) OVER (ORDER BY date) AS sales_change

FROM

daily_sales;

```

In the example above, `LAG(sales, 1)` fetches the sales amount from the previous day. Subtracting this from the current day's sales gives us the change in sales.

### LEAD: Accessing Subsequent Rows

The `LEAD` function does the opposite of `LAG`; it allows you to access the value from a subsequent row. This is useful when you need to compare the current row with the next one.

#### Example: Projecting Next Day Sales

```sql

SELECT

date,

sales,

LEAD(sales, 1) OVER (ORDER BY date) AS next_sales

FROM

daily_sales;

```

Here, `LEAD(sales, 1)` fetches the sales amount for the next day, which can be helpful for projections and trend analysis.

## FIRST_VALUE and LAST_VALUE

These functions help you retrieve the first or last value in a window frame, based on the ordering specified.

### FIRST_VALUE: Getting the First Value in a Window Frame

`FIRST_VALUE` is useful when you want to get the initial value of a column in a particular window or partition.

#### Example: Getting Initial Price in a Time Frame

```sql

SELECT

date,

stock_price,

FIRST_VALUE(stock_price) OVER (PARTITION BY stock_id ORDER BY date) AS initial_price

FROM

stock_prices;

```

In this example, `FIRST_VALUE(stock_price)` returns the initial stock price for each `stock_id` over the specified time period.

### LAST_VALUE: Getting the Last Value in a Window Frame

`LAST_VALUE` is similar but fetches the last value in the window frame.

#### Example: Getting Closing Price in a Time Frame

```sql

SELECT

date,

stock_price,

LAST_VALUE(stock_price) OVER (PARTITION BY stock_id ORDER BY date

ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS closing_price

FROM

stock_prices;

```

The windowing clause `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` ensures that the last value is always fetched for each `stock_id`.

## NTH_VALUE: Accessing the N-th Row in a Window Frame

`NTH_VALUE` is used to get the value of the N-th row in a window frame.

#### Example: Getting the Third Highest Salary

```sql

SELECT

employee_id,

salary,

NTH_VALUE(salary, 3) OVER (ORDER BY salary DESC) AS third_highest_salary

FROM

employees;

```

In this example, `NTH_VALUE(salary, 3)` retrieves the third highest salary from the list.

## Summary

Over the course of this series, we’ve delved into the versatile world of SQL window functions, contrasting them against `GROUP BY` for more complex aggregations, exploring ranking and ordered functions, and now examining advanced window functions akin to Excel operations.

### Key Takeaways:

- **Efficiency**: Window functions eliminate the need for complex joins and nested queries, making your SQL more efficient.

- **Business Value**: By employing these functions, you can perform sophisticated data analysis and reporting directly in SQL, providing actionable insights to drive business decisions.

- **Flexibility**: Functions like `LAG`, `LEAD`, `FIRST_VALUE`, `LAST_VALUE`, and `NTH_VALUE` offer a broad range of capabilities for accessing and analyzing sequential data.

Stay tuned for the next part of our series, where we will explore even more advanced features of SQL to supercharge your data analysis capabilities.

Happy querying!