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

#### Example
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

## 2. Installing MCP server
* To install the MCP servers use the below command
```md
claude mcp add <name> --scope <scope> -- <command>
```
#### Scope
* `--scope user` -> stored in ~/.claude.json -> accessible to You, across all projects
* `--scope project` -> .mcp.json in project root -> Everyone in the project
* `(no flag)` -> ~/.claude.json (local) -> You, current project only

#### Transport Types
* stdio — runs locally via a command
```md
claude mcp add context7 --scope project -- npx -y @upstash/context7-mcp
```
* HTTP — connects to a remote server
```md
claude mcp add context7 --scope project --transport http https://mcp.context7.com/mcp
```
* With JSON config
```md
claude mcp add-json context7 '{"command":"npx","args":["-y","@upstash/context7-mcp"]}'
```
* Manual config `.mcp.json`
```md
{
  "mcpServers": {
    "context7": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    },
    "supabase": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@supabase/mcp-server-supabase"],
      "env": {
        "SUPABASE_URL": "your-url",
        "SUPABASE_KEY": "your-key"
      }
    }
  }
}
```
#### Managing servers
```md
claude mcp list                        # list all servers
claude mcp get <name>                  # details of a server
claude mcp remove <name>               # remove (default scope)
claude mcp remove <name> --scope user  # remove from specific scope
```

#### Important notes

* Always run the command from inside your project root
* The `--` separator is required before the command for stdio servers
* `-y` flag in npx auto-confirms install without prompting
* After adding a server, restart Claude Code or run `/mcp` to verify connection
* For project scope, `.mcp.json` is auto-created if it doesn't exist

## 3. Context7 MCP Server
* LLMs rely on outdated training data. When you're using newer versions of libraries or frameworks, they often hallucinate.
* Context7 solves this — it's an MCP server that dynamically injects up-to-date, version-specific documentation into your prompts. 
* Whenever you write a prompt that includes `"use context7"`, the server fetches current official documentation and code examples and integrates them directly into the context window for your AI assistant
* In short — instead of Claude guessing from stale training data, it gets the actual, current docs for whatever library you're using.
* official page - https://context7.com/
* installation guide https://context7.com/docs/resources/all-clients#claude-code

#### I. Installation
* `--scope project` -> For project level scope, so we can see the MCP configuration in the project directory, prefer this
* `--scope global` -> It will add globally to claude code, any project on your computer
* `--scope local` -> default scope
```md
claude mcp add context7 --scope project -- npx -y @upstash/context7-mcp
```
* After executing the command it will create `mcp.json` file
```md
{
  "mcpServers": {
    "context7": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y", 
        "@upstash/context7-mcp"
      ],
      "env": {}
    }
  }
}
```

#### II. Verify installation
After installing the package, verify the mcp server is available
```md
claude mcp list
```
* Then inside claude type `/mcp`
* It will display list of available MCP servers

#### III. Using the MCP server
* Use the prompt `set up authentication with Supabase. use context7`
* Another prompt `can you check the latest tailwind docs to see if the theme variables are correctly configured in global css file. use context7 @src/app/global.css`

#### IV. Adding to memory
* In claude add this prompt
`#Use context7 to check up-to-date docs when needed for implementing new libraries or frameworks, or adding features using them`
* Then if we go to `CLAUDE.md` we will see this is added
* So everytime the MCP server will be called to refer latest docs.

#### IV. Tips
* When we do `/mcp` and we see the MCP has failed
* Press enter to get inside and try to reconnect
* Sometimes after installing the mcp server if we do `/mcp` we won't see the server in the list
* We will have to debug and fix the issue in that case.


## 4. Playwright MCP server
* Playwright MCP server allows claude to launch URL, take screen shots
* Install the mcp server 
```md
claude mcp add playwright --scope project -- npx @playwright/mcp@latest
```
* It will update in the `.mcp.json` file
```md
{
  "mcpServers": {
    "playwright": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "@playwright/mcp@latest"
      ],
      "env": {}
    }
  }
}
```
* Add the below prompt
```md
open a browser and navigate to wikipedia.com and give me a summary of the site
```
