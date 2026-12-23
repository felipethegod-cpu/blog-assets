# Decorators in Python: Supercharging PySpark Functions Across Distributed Nodes

If you've ever found yourself writing the same boilerplate code around your PySpark functions—logging, timing, retrying, or even broadcasting data—Python decorators are here to save the day. Decorators are like the Swiss Army knife of Python: they let you wrap a function with reusable logic, making your code cleaner, more modular, and easier to maintain.

But what happens when you need to apply this logic across a distributed system like PySpark, where your code runs on multiple nodes? Let’s dive into how decorators can work hand-in-hand with PySpark to make your life easier.

---

## What Are Decorators?

In Python, a decorator is a function that takes another function as input, adds some behavior to it, and returns the modified function. Think of it as a wrapper that enhances your function without changing its core logic.

Here’s a simple example:

```python
def log_execution_time(func):
    def wrapper(*args, **kwargs):
        import time
        start_time = time.time()
        result = func(*args, **kwargs)
        end_time = time.time()
        print(f"{func.__name__} executed in {end_time - start_time:.2f} seconds")
        return result
    return wrapper

@log_execution_time
def my_function():
    print("Doing some heavy computation...")
    time.sleep(2)

my_function()
```

Output:
```
Doing some heavy computation...
my_function executed in 2.00 seconds
```

This decorator logs the execution time of any function it wraps. Neat, right?

---

## Why Use Decorators with PySpark?

In PySpark, you often need to run the same logic across multiple nodes in a distributed environment. For example:
- Broadcasting shared data (like lookup tables) to all nodes.
- Logging or timing the execution of transformations.
- Retrying failed tasks due to transient errors.

Writing this logic repeatedly is tedious and error-prone. Decorators let you encapsulate this behavior and apply it consistently across your PySpark functions.

---

## Example: Broadcasting Data with a Decorator

Let’s say you’re working on a financial application where you need to broadcast a lookup table (e.g., currency conversion rates) to all nodes. Instead of manually broadcasting the data every time, you can create a decorator to handle it.

Here’s how:

```python
from pyspark.sql import SparkSession
from pyspark.broadcast import Broadcast

def broadcast_data(broadcast_var_name, data):
    def decorator(func):
        def wrapper(*args, **kwargs):
            spark = SparkSession.getActiveSession()
            if spark is None:
                raise RuntimeError("No active Spark session found!")
            
            # Broadcast the data
            broadcast_var = spark.sparkContext.broadcast(data)
            
            # Add the broadcast variable to kwargs
            kwargs[broadcast_var_name] = broadcast_var
            
            # Execute the function
            result = func(*args, **kwargs)
            
            # Clean up the broadcast variable
            broadcast_var.unpersist()
            
            return result
        return wrapper
    return decorator

# Example usage
@broadcast_data("currency_rates", {"USD": 1.0, "EUR": 0.85, "GBP": 0.73})
def convert_currency(df, currency_rates: Broadcast):
    from pyspark.sql.functions import col, when
    
    rates = currency_rates.value
    return df.withColumn(
        "converted_amount",
        col("amount") * when(col("currency") == "USD", rates["USD"])
                       .when(col("currency") == "EUR", rates["EUR"])
                       .when(col("currency") == "GBP", rates["GBP"])
    )

# Create a Spark session
spark = SparkSession.builder.appName("DecoratorExample").getOrCreate()

# Sample DataFrame
data = [("USD", 100), ("EUR", 200), ("GBP", 150)]
df = spark.createDataFrame(data, ["currency", "amount"])

# Apply the function
result_df = convert_currency(df)
result_df.show()
```

Output:
```
+--------+------+----------------+
|currency|amount|converted_amount|
+--------+------+----------------+
|     USD|   100|           100.0|
|     EUR|   200|           170.0|
|     GBP|   150|           109.5|
+--------+------+----------------+
```

### What’s Happening Here?
1. The `broadcast_data` decorator takes the name of the broadcast variable and the data to broadcast.
2. It wraps the function, broadcasts the data, and passes it as an argument to the function.
3. After the function executes, it cleans up the broadcast variable to free up memory.

---

## Why This Approach Rocks
- **Reusability**: You can reuse the decorator across multiple functions without duplicating code.
- **Consistency**: Ensures that the same logic is applied uniformly across your PySpark jobs.
- **Efficiency**: Broadcasting data once and reusing it across nodes saves network overhead and memory.

---

## Bonus: Combining Multiple Decorators

You can stack decorators to add multiple behaviors to a single function. For example, you might want to log the execution time *and* broadcast data:

```python
@log_execution_time
@broadcast_data("currency_rates", {"USD": 1.0, "EUR": 0.85, "GBP": 0.73})
def convert_currency(df, currency_rates: Broadcast):
    # Function logic here
    pass
```

This will log the execution time *and* broadcast the currency rates before running the function.

---

## Caveats and Best Practices
1. **Broadcast Size**: Be mindful of the size of the data you’re broadcasting. Large datasets can overwhelm memory on worker nodes.
2. **Decorator Order**: The order of decorators matters. The topmost decorator is applied last.
3. **Error Handling**: Add error handling to your decorators to gracefully handle failures in distributed environments.

---

## Wrapping Up

Decorators are a powerful tool in Python, and when combined with PySpark, they can make your distributed data processing workflows cleaner and more efficient. Whether you’re broadcasting data, logging, or retrying tasks, decorators help you focus on the core logic while keeping your code DRY (Don’t Repeat Yourself).

So next time you find yourself writing the same code over and over, ask yourself: *Can a decorator solve this?* Chances are, the answer is yes.

Happy coding, and may your Spark jobs always run efficiently! 🚀