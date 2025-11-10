# 🦉 Caddy

Caddy is a Retrieval-Augmented Generation (RAG) platform combining:

- `model`: A FastAPI-based document management service backed by Qdrant
- `frontend`: A nextjs admin site for managing document collections and permissions within a web GUI

What does this really mean?

Caddy is a filestore for uploading your documents into the concept of `collections`. Each collection can be whatever you want it to be - a collection of guidance information, a collection of datasets or a collection of team research documents. Caddy then uses qdrant to convert these documents into a mathematical representation for comparisons.

The admin portion of caddy allows users to create, edit and destroy collections, as well as add resources and users.

Caddy exposes both a REST API for the handling of files and collections from the above mentioned admin interface, as well as exposing an [MCP](https://modelcontextprotocol.io/docs/getting-started/intro) interface for handling MCP client calls via an LLM. At this point is where the comparison using embedding comes in - returning matches here provides the LLM with document context.

## 📦 Components

| Folder   | Description                            |
|----------|----------------------------------------|
| `model`  | Qdrant integration and document ingestion     |
| `frontend`| Document and user management   |

## 🧒 Child pages

- [Separate MCP servers per collection SPIKE](https://github.com/i-dot-ai/caddy/wiki/Separate-MCP-servers-per-collection-SPIKE)
- [Running costs](https://github.com/i-dot-ai/caddy/wiki/running-costs)
- [Qdrant vs Opensearch: FIGHT!](https://github.com/i-dot-ai/caddy/wiki/Qdrant-vs-Opensearch:-FIGHT!)
- [Authentication & Authorisation](https://github.com/i-dot-ai/caddy/wiki/Authentication-&-Authorisation)
- [Technical notes](https://github.com/i-dot-ai/caddy/wiki/Technical-notes)
- [Design and User Research notes](https://github.com/i-dot-ai/caddy/wiki/Design-and-User-Research-Notes)
