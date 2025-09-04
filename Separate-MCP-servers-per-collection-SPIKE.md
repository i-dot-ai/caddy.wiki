## What was investigated

Can we have each collection act as a separate MCP server?

## Why did we investigate this

Having each collection act as a separate MCP server would open up opportunities to customise behaviour for individual servers.

## How did we investigate this

Currently, we use the low-level MCP server SDK to allow us to have a particular MCP bind architecture:

- All collections live in 1 single MCP server
- This single MCP server is bound to a particular URL stub as a starlette app
- Low-level MCP SDK allows us to take in the collection name as a parameter on the `call_tool` endpoint, combining all collections in to a single MCP server and tool

To investigate this, we tried binding separate MCP servers to different URL stubs - we did this by creating a separate MCP server for each collection slug, and then binging the server to the given slug.

## Findings

We found that while this is _technically_ at least partially possible, it created FAR more technical complication than is warranted.

MCP servers could only be logically bound at server startup without significant work, if at all, to make them bindable post-launch.

Doing this would require that either custom logic is implemented in gov-ai-client to acknowledge all these new servers, and for caddy to expose an endpoint to get all the new servers, or to manually add each one to gov-ai-clients list of servers.