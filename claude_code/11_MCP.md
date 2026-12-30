
MCP (Model Context Protocol) is a standard way to plug Claude Code into other tools and information. (this lesson)

What Can You Do With It?

First, it's important to understand the concept of "tools" in agentic AI. Tools give agents like Claude Code the ability to perform actions that help them complete tasks more effectively. This is different from typical AI, where you just get a text response back.


For example, if your team uses Linear for project management, you can add a Linear MCP server to bring in the details of your specific issues. If you need up-to-date documentation for a dependency, a docs MCP server like Context7 can provide that to Claude Code.


Why it matters: much of what you work with isn't in your code. It's in a project tracker, a database or online docs. MCP lets Claude reach it. For example, with a Linear MCP server, Claude can look up the details of a ticket instead of you pasting them in.

How to use it:

Add a connection ("server") with claude mcp add. HTTP servers are services hosted online, and stdio servers run on your own computer.

Choose who gets it: local (you, in this project), user (you, in all projects) or project (everyone on the codebase, through a shared .mcp.json file).

Check on it by typing /mcp inside Claude Code.

Two cautions:

Only add servers you trust, since a server can direct Claude to run code.

Each server takes up a bit of Claude's context (its working memory), so turn off the ones you aren't using.

In one line: tools let Claude do things, and MCP is how you give it more tools.


Adding an MCP Server

You can add MCP servers with the 'claude mcp add' command. 

There are two main types:

HTTP servers are for remote services. These are hosted by the service provider and connect over the network.

Stdio servers are for local processes that run on your machine.


Here is one example of each way to add an MCP server in Claude Code. Run these commands in your terminal, not inside a Claude Code session.

1. HTTP server (remote service)

Use this when the server is reached at a URL. This example connects to Linear's hosted server:

'claude mcp add --transport http linear https://mcp.linear.app/mcp'

--transport http: connect over the network

linear: the name you choose

The last part is the server's URL

Linear requires you to sign in. Run /mcp inside Claude Code to do that. Then try asking: "Get the newest issue in Linear."

2. Stdio server (local process)

Use this when the server is a program that runs on your machine. This example runs a Python script:

'claude mcp add rooms -- python path/to/server.py'

rooms: the name you choose

--: separates Claude's options from the command that starts the server

python path/to/server.py: replace this with the path to your own MCP server script

Then try asking: "Find a room for six people tomorrow at 2 p.m." This works if your script provides a room booking tool.


Check the connection

claude mcp list

You can also run /mcp inside a session to see each server's status. Add only servers you trust, since a server can direct Claude to run code.


Scoping Servers

MCP servers can be scoped in three ways:

Local — only available in the current project, just for you.

User — available across all your projects.

Project — uses a .mcp.json file that you check into version control so anyone on the codebase gets the exact same servers automatically.

Context Costs

MCP servers add their tool names and instructions to your context window, even when you're not actively using them. Each connected server takes some space, so run /mcp to see what's connected and disable anything you're not actively using.

Recap

MCP connects Claude Code to your external tools and data sources. Add servers with claude mcp add. Scope them to your project with .mcp.json so your team gets them automatically. And keep an eye on context usage by disabling servers you're not actively using.



