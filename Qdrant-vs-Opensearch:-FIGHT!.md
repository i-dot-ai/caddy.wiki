## TL:DR

Opensearch is really expensive and sort of ties you to aws as a cloud. Qdrant is self-hostable fully featured (and works nicely when doing that locally, unlike opensearch, which is a pain to browse locally), and can be run in an ECS, so the cost savings can be in the $1000s just for this switch.

## What are opensearch and qdrant

[Opensearch](https://opensearch.org/) and [qdrant](https://qdrant.tech/) are vector databases, used to store embeddings of documents uploaded to caddy. These vectors are mathematical representations of data, in a format that allows rapid comparison on both similarity and semantics. In caddy, this means that we use this database to store your uploaded documents, so when queried via MCP (such as by using gov-ai-client to call a caddy tool) we can use the query and associated keywords to match any related documents, and give these as context to the LLM for your current chat.

An example of a vector

<img width="935" height="388" alt="image" src="https://github.com/user-attachments/assets/7cbcd0f4-bc47-46e3-b449-760157a7ca86" />

## Why did we decide to switch

Caddy currently costs us about $2500/mo to run on minimal resources. $2380 of that is just on Opensearch, which is quite overkill for what we need. Originally, Opensearch had a bit of a monopoly on vector stores, but as RAG and embedding becomes more common and popular for LLM-based use-cases in particular, other contenders such as qdrant have entered the market.

We've decided to switch now as we would like to reduce the tech-debt associated with the product, and lower the running cost. While we have the contextual knowledge needed to make this change, we might as well do it.

## What will/did the switch look like

The switch will hopefully not be noticed by users, it makes no fundamental change to the user experience.

For the steps taken for the change, it looks like this:

- Notify users of out-of-hours maintenance (to avoid them adding files while the migration happens)
- Spin up qdrant service and make sure it starts healthily in aws
- Take a backup of the database (to preserve embeddings in case the migration fails)
- Spin up the backend service
  - Check the backend starts healthily and reports a healthy qdrant connection
  - Check the logs for the psql -> qdrant embedding migration
- Once a successful migration has been run, verify the documents still get uploaded, deleted, downloaded and viewed successfully
- Test using gov-ai-client that chats still work as expected

*All of this was done on dev and preprod first to ensure the process worked*
