
A subagent is a helper that Claude Code hands a side task to, so your main conversation doesn't get cluttered.

Why it matters: Claude has a limited working memory, called the context window. Every file it reads and every search it runs takes up space there.

Analogy: You ask a coworker, "Which part of our code handles refunds?" They go dig through 15 files and come back with the answer. You get the answer without all the digging.

How it works:

Claude gives the subagent a task.
The subagent works in its own separate context window.
It sends back a short summary, and only that lands in your main conversation.
The tradeoff: You don't see in your main conversation how it reached its answer.

Using one: Claude Code has some built in, such as Explore for searching code and Plan for research during plan mode. You can also make your own by asking, for example:

Creating Your Own Subagent

Subagents are defined in Markdown files with YAML frontmatter. The easiest way to get started is to let Claude generate one for you. Describe the subagent you want and where to save it:

Create a code-reviewer subagent in .claude/agents/ that reviews code for bugs and readability. Make it read-only.

Subagents can be customized further. Here are some highlights:


Persistent memory lets your subagent retain memory across conversations. This is great if you're using it consistently on the same projects.

Preload skills into subagents by adding the skills key and listing skills by name. Note that unlike skills in your main conversation, the entire skill is loaded into context here. 







