# Borneo Eatery API

Restaurant ordering API with an AI assistant that finds dishes by meaning and manages the customer's cart through chat.

**My role:** sole developer of the API and the [web interface](https://github.com/Nazirii/borneo-eatery-rag-ui)

## Features

- Semantic menu search over 50 menu items with pgvector
- Chat assistant that recommends dishes from the real menu (retrieval-augmented generation)
- Function calling: add, view, change, and remove cart items, check out, and check order status
- Conversation history with function results, so the assistant remembers the cart
- REST endpoints for menu, cart, and orders

## How a chat message is handled

```mermaid
sequenceDiagram
  autonumber
  actor C as Customer
  participant A as Laravel API
  participant D as PostgreSQL + pgvector
  participant G as Gemini

  C->>A: message and chat history
  rect rgba(128, 128, 128, 0.12)
    Note over A,G: Retrieval: find dishes by meaning
    A->>G: embed the message
    G-->>A: vector
    A->>D: cosine similarity search
    D-->>A: closest dishes
  end
  A->>G: history, dishes, and message
  alt the customer only asks
    G-->>A: answer
  else the customer wants an action
    G-->>A: function call, for example add_to_cart
    A->>D: update cart or create order
    A->>G: function result
    G-->>A: answer
  end
  A-->>C: reply
```

## Example

![Example conversation traced through retrieval and function calling](docs/images/example-conversation.svg)

## Main decisions

| Decision | Reason |
|---|---|
| Vectors stored in PostgreSQL with pgvector | menu data and embeddings stay in one database |
| Similarity threshold on search results | unrelated dishes are not sent to the model |
| Menu IDs included in the context | the model can call cart functions without asking the customer |
| Chat history kept by the client | the API stays stateless between messages |

## Tech stack

Laravel 12, PHP, PostgreSQL with pgvector, Gemini (`text-embedding-004`, `gemini-2.5-flash`).

Endpoints: [API_DOCUMENTATION.md](API_DOCUMENTATION.md)

## Run locally

Requires PHP 8.3, Composer, PostgreSQL with the pgvector extension, and a Gemini API key.

```bash
composer install
cp .env.example .env        # set database values and GEMINI_API_KEY
php artisan key:generate
psql -d <database> -c "CREATE EXTENSION IF NOT EXISTS vector;"
php artisan migrate --seed
php artisan serve
```

## Limitations

- The menu and order endpoints have no login.
- No automated tests for the assistant.
- Model names may need updating if Google retires them.
