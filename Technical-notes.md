## MCP server

The MCP server is part of the caddy repo, and lives [here](https://github.com/i-dot-ai/caddy/blob/main/model/api/mcp_app.py). This MCP server is attached as a starlette application to the running fastapi application. We use the low-level MCP SDK for creating this. It is pinned at version 1.8.0 currently, as later versions break the implementation. Each `collection` in caddy corresponds to an individual MCP tool in the MCP server.

### How does MCP work in the context of gov-ai

Gov-ai is our chat application, run as a separate repo, but somewhat tied to this application. 

The flow for MCP is as follows:

- gov-ai gathers information on tool availability at application start
- when a user submits a chat, gov-ai makes a call using the langchain sdk to an LLM, and passes the list of available tools as part of this
- the LLM decides whether to call any tools, and an initial response is given with any tools to call
- langchain in gov-ai then calls any tools that the llm requested
- each tool response is then passed back to the llm for another chat completion with the additional context
- the llm then replies with its final answer

## Document sourcing

LLM's are notorious for trying, sometimes unsuccessfully, to think they know better. It's a fairly [well-known pattern](https://www.thegalah.com/how-to-prevent-mangled-urls-in-openai-llm-chat-completions-api) with LLMs that they tend to mangle URLs. After completing many attempts at prompt engineering different behaviour, we found that it is _very_ difficult to convince the LLM to leave a link alone.

For example, we saw that when giving the LLM a presigned S3 url for downloading original documents, the LLM almost always removed the query string from the link, rendering it useless. We also found that sometimes it would change the name of query string keys, also breaking the link. In rare occasions, the LLM would leave the link itself working, but would mangle the markdown rendering of it to the point it became useless.

The workaround for this we decided, would be to have caddy serve the files as a download in its own endpoints. The upside would be the lack of need for direct S3 links, and therefore any query strings, and increased control of document access. The downside, however, would be tying gov-ai and caddy together even further, far increased complexity just for file downloads, and the unknown factor of the LLM still possibly mangling the links.

## Can it be genericised?

Short answer, yes. Long answer, yes but with a bit of work in specific areas.

Most of the genericisation will have to happen in gov-ai. It relies on some specific things available in caddy, specifically around the MCP calls. Caddy itself is quite generic, and just contains some specific business logic around permissions etc. that can be removed or modified as required.

## Scaling considerations

For scaling, the caddy side should handle scaling horizontally pretty nicely. Currently, we haven't found any issue with load on any part of the system. The part that will likely produce issues would be:

- large simultaneous file uploads (should probably use stream if possible) would probably affect the memory on the container
- large number of documents in the vector database would slightly slow down search _eventually_
- gov-ai will only support a single container instance at the moment, due to local storage of session data (sticky sessions might fix this)

## File ingestion issues

We've found a couple of pain-points so far when ingesting documents into the system. Specifically in the chunking, embedding and converting steps of the ingestion. The main problems are the following:

- Verifying the file is of the expected format, for security reasons
- Links within .md files being loaded when browsing document chunks in caddy-admin
- Special symbols in files can cause markitdown to skip entire sections of content
- No retry or reporting of issues within the files during upload

To rectify most of these, building a proper document parsing, processing and embedding pipeline would be the most effective solution