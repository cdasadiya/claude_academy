Claude Code is Claude working in your terminal: it can do things, not just talk about them. 


You give it a task, and it works in a loop:

Look: it gathers what it needs, such as by reading your files.

Act: it edits a file or runs a command.

Check: it tests whether that worked. If not, it goes around again.

You can interrupt or redirect it at any point.

Three things make this work:

Tools are its hands. They let it read files, run commands or search the web.

Context is its working memory. It has a size limit, so before it fills up, Claude Code summarizes or drops older material (called compaction).

Permissions set how much it can do without asking you:

Manual: asks before editing files or running commands (some read-only ones don't need it).

Accept edits: edits files and runs common file commands without asking, including rm, which deletes.

Plan mode: explores and makes a plan before starting work.

Auto: works mostly without asking, while a safety check blocks risky actions. This is the default for new terminal and VS Code sessions, though your version and settings can change that.

Example: you say "fix this bug." Claude reads the code, changes it, runs the tests, and tries again if they fail.



