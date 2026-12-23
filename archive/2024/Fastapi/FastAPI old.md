
2024-06-1319:43
Status:
Tags:


# References

1. **Instalação do FastAPI e Uvicorn**:

Para começar, você precisa instalar o FastAPI e o Uvicorn (um servidor ASGI para rodar a aplicação):

```sh

pip install fastapi uvicorn

```

2. **Código para a API**:

Abaixo está o código Python para criar a API. Ele inclui rotas para consultar todos os itens, consultar um item específico com base no seu ID, e para adicionar um novo item.

```python

from fastapi import FastAPI, HTTPException

from pydantic import BaseModel

from typing import List

app = FastAPI()

# Estrutura dos dados

class Item(BaseModel):

id: int

name: str

description: str = None

# Banco de dados fictício (em memória)

fake_db: List[Item] = []


@app.get("/items/", response_model=List[Item])

async def get_items():

	return fake_db

@app.get("/items/{item_id}", response_model=Item)

async def get_item(item_id: int):
	
	for item in fake_db:
	
	if item.id == item_id:

	return item

raise HTTPException(status_code=404, detail="Item not found")

@app.post("/items/", response_model=Item)

async def create_item(item: Item):
	
	fake_db.append(item)
	
	return item

```

3. **Rodando a aplicação**:

Salve o código acima em um arquivo chamado `main.py`. Para rodar a aplicação, utilize o comando abaixo:

```sh

uvicorn main:app --reload

```

O `--reload` faz com que o servidor recarregue automaticamente sempre que você fizer mudanças no código, o que é útil durante o desenvolvimento.

4. **Testando a API**:

- Para consultar todos os itens, faça uma requisição GET para `http://127.0.0.1:8000/items/`.

- Para consultar um item específico (por exemplo, com ID 1), faça uma requisição GET para `http://127.0.0.1:8000/items/1`.

- Para adicionar um novo item, faça uma requisição POST para `http://127.0.0.1:8000/items/` com um corpo JSON. Por exemplo:

```json

{

"id": 1,

"name": "Item 1",

"description": "This is item 1"

}

```

5. **Testando com cURL**:

Você pode testar a inserção de itens usando cURL no terminal. Por exemplo:

```sh

curl -X POST "http://127.0.0.1:8000/items/" -H "Content-Type: application/json" -d '{"id": 1, "name": "Item 1", "description": "This is item 1"}'

```

Com isso, você tem uma API básica funcionando com FastAPI que suporta tanto consultas quanto adições de dados. Claro que, em um ambiente de produção, você queria armazenar dados em um banco de dados real em vez de uma lista em memória, mas isso dá uma boa base para você começar. Se tiver mais perguntas ou quiser aprofundar mais, fique à vontade para perguntar!