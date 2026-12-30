
Context management is about keeping Claude's short-term memory from getting cluttered.

The idea: The "context window" is like a desk with limited space. Every message you send, every file Claude reads and every command it runs puts more paper on the desk.

When the desk gets full: Claude Code automatically "compacts" it, which means it summarizes what happened and clears out less important material. Some details can get lost.

Three commands:

Command	What it does	Use it when
/context	Shows what's taking up space	You want to check
/compact	Summarizes the session so far	You're continuing the same feature
/clear	Wipes the session and starts fresh	You're starting something new

Ways to save space:

Be specific. Clear instructions mean Claude has less searching to do.

Turn off MCP servers you don't need. These are connections to outside tools, and each takes some space.

Use subagents. These are helpers with their own separate memory. They do the digging and bring back only a summary.

To have Claude remember something across sessions, put it in your CLAUDE.md file.



