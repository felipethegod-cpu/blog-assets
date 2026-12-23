

## Creating an API with FastAPI: Step-by-Step Guide

### Introduction

In this blog post, we'll delve into how to create an API using FastAPI, a modern Python framework designed for building APIs with high performance. We will create a simple API that allows users to add, update, and query items stored temporarily in memory.

### Pre-requisites: Installation of FastAPI and Uvicorn

Before diving into the code, we need to install `FastAPI` and `Uvicorn`, an ASGI server to run our application. Run the following command in your terminal:

```sh
pip install fastapi uvicorn
```

### Project Structure

We'll start by creating a file named `main.py`, which will contain all the code for our application.

### 1. Setting Up FastAPI

The first step is to import the necessary modules and initialize the FastAPI app.

```python

from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from typing import List
app = FastAPI()

```

- **FastAPI**: The core library for building the API.

- **HTTPException**: This handles HTTP exceptions.

- **BaseModel**: Part of Pydantic, used for data validation.

- **List**: Used for type hinting.

### 2. Defining the Data Model

Next, we'll define the data model using Pydantic's `BaseModel`. This model will describe the structure of the data we want to store and process.

```python

class Item(BaseModel):
	id: int
	name: str
	description: str = None

```

- **Item**: Our data model with three fields: `id`, `name`, and `description`. The `description` field is optional.

### 3. In-Memory Database

For simplicity, we'll use a list to simulate a database.

```python

fake_db: List[Item] = []

```

- **fake_db**: This list will store instances of `Item` during the application's runtime.

### 4. Define the Root Endpoint

We'll start by defining a simple root endpoint to ensure our application is running.

```python

@app.get("/")
async def root():
	return {"message": "Hello World"}

```

This endpoint returns a JSON message saying "Hello World" when accessed.

### 5. Implementing API Endpoints

#### a) Retrieve All Items

To retrieve all items in our "database", we'll define a GET endpoint.

```python

@app.get("/items/", response_model=List[Item])

async def get_items():

	return fake_db

```

This endpoint returns the list of all items.

#### b) Retrieve a Specific Item

To retrieve a specific item by its ID:

```python

@app.get("/items/{item_id}", response_model=Item)

async def get_item(item_id: int):

	for item in fake_db:

		if item.id == item_id:

			return item

	raise HTTPException(status_code=404, detail="Item not found")

```

- `item_id`: The item's ID passed as a path parameter.

- This function searches the list for an item with the given ID and returns it if found. If not, it raises a 404 error.

#### c) Create a New Item

To add new items to our list:

```python

@app.post("/items/", response_model=Item)

async def create_item(item: Item):

	for existing_item in fake_db:

		if existing_item.id == item.id:

			raise HTTPException(status_code=400, detail="Item already exists")

	fake_db.append(item)

	return item

```

- **create_item**: This function checks if an item with the same ID already exists. If it does, it raises a 400 error. Otherwise, it adds the item to the list.

#### d) Update an Existing Item

To update an existing item by its ID:

```python

@app.put("/items/{item_id}", response_model=Item)

async def update_item(item_id: int, updated_item: Item):

	for idx, existing_item in enumerate(fake_db):

		if existing_item.id == item_id:

			fake_db[idx] = updated_item

			return updated_item

	raise HTTPException(status_code=404, detail="Item not found")

```

- **update_item**: The function updates an item if it exists, otherwise raises a 404 error.

### Running the Application

Save your file as `main.py`. To run the application, execute the following command:

```sh

uvicorn main:app --reload

```

The `--reload` flag enables auto-reloading, meaning the server will restart whenever you make changes to the code. This is useful during development.

### Testing Your API

You can test the API using tools like `curl`, Postman, or even a web browser. Here are some `curl` commands for testing:

#### a) Add New Items

```sh
curl -X POST "http://127.0.0.1:8000/items/" -H "Content-Type: application/json" -d '{"id": 1, "name": "Item 1", "description": "This is item 1"}'
```

```sh
curl -X POST "http://127.0.0.1:8000/items/" -H "Content-Type: application/json" -d '{"id": 2, "name": "Item 2", "description": "This is item 2"}'
```

#### b) Update an Item

```sh
curl -X PUT "http://127.0.0.1:8000/items/1" -H "Content-Type: application/json" -d '{"id": 1, "name": "Updated Item 1", "description": "This is the updated item 1"}'
```

#### c) Retrieve All Items

```sh

curl -X GET "http://127.0.0.1:8000/items/"

```

#### d) Retrieve a Specific Item

```sh

curl -X GET "http://127.0.0.1:8000/items/1"

```

### Conclusion

In this blog post, we've built a simple API using FastAPI that allows you to add, update, and fetch items stored in memory. This example serves as a foundational understanding of how to use FastAPI for basic CRUD operations. For more complex scenarios, you might want to connect to a real database, handle authentication, and much more, which FastAPI also supports elegantly.

Feel free to explore and expand upon this example to suit your needs. Happy coding!