The import works in pytest and fails in the job. Same files, same folder.

It happens because Python looks in a different place depending on how you start it. "python jobs/daily_sales.py" and "python -m jobs.daily_sales" do not search the same folders, and sys.path.append("..") only hides the problem.

The fix is to install your own project, like any other package. And if you keep the code inside a src/ folder, your tests stop passing on code that never made it into the package.

I broke a small project on purpose to show both cases, with the pyproject.toml to copy:

{url}

src or flat: which one do you use in your data projects?

#Python #DataEngineering #Pytest
