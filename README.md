# AI Registry — mcporigin

Organization repository for the [AI Registry](https://github.com/eclipsefdn-ai-registry/ai-registry-core), maintained by [mcporigin](https://mcporigin.dev).

## What an approval means

An approval from mcporigin means **operator confirmed**: on the date in the file, public metadata showed that the organization a server is named for operates every Streamable HTTP URL in its MCP Registry entry. `version` is the registry version that was checked.

An entry can also list a URL of the older SSE transport. mcporigin does not read those: such a URL is covered by the confirmed URL on the same host.

It is not a security review. mcporigin does not look at a server's tools, code or behaviour. Servers with a local package are left out, because mcporigin only checks remote URLs.

The current evidence for a server is at `https://mcporigin.dev/server/?name=<serverId>`.

## Documentation

See the [Organization Guide](https://github.com/eclipsefdn-ai-registry/ai-registry-core#organization-guide) in the central repository for how organization repos work, how to add approvals, and how validation runs.
