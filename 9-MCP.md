* Claude Code can read files and run bash commands natively.
* But what about external content — like Figma designs or Slack messages?
* **MCP (Model Context Protocol)** is an open protocol that lets anyone build and expose tools to an AI agent. You create an MCP server, and Claude gains access to whatever tools and data that server exposes.

<img src="https://github.com/biswajitsundara/claude/blob/master/assets/mcp/mcp-diagram1.png" width="600" alt="alt text">

## 1. MCP (Model Context Protocol)
* MCP stands for Model Context Protocol, a standard designed by Anthropic that allows AI models to interact with external data sources, services, and APIs
* Each MCP server is built for a specific purpose — exposing its own set of tools to interact with a particular external source or service
* When using Claude inside a project, it only has access to the current project's context and can make changes within it — but it lacks the built-in ability to reach outside of that
* For example, if you want Claude to analyze your database tables or create new ones, it has no tools to do that — this is exactly where MCP servers come in
* MCP servers bridge that gap by giving Claude Code the ability to connect and communicate with those external sources
* It is designed so that AI models can interact with external sources by connecting to MCP servers, which provide them with additional tools and context

#### I. Example
* When we install the Supabase MCP server, Claude gets access to tools like list_tables, execute_sql, and more
* So when we give a prompt like `"read the blogs table in Supabase and build the app around it"`, Claude looks for a tool it can use — and finds one in the Supabase MCP server
* That tool is simply a function defined in the server that knows how to reach out to Supabase and fetch the data
* The tool runs, gets the data, and returns it to Claude — which then decides how to build the app around it
* One important thing to note — Claude itself never directly reaches out to Supabase; the MCP server does that on its behalf
```
┌─────────┐         ┌────────────────────┐         ┌──────────┐
│         │         │  Supabase MCP      │         │          │
│ Claude  │ ──────► │  - list_tables     │ ──────► │ Supabase │
│         │         │  - execute_sql     │         │          │
└─────────┘         │  - deploy_edge_fn  │         └──────────┘
                    └────────────────────┘
```



