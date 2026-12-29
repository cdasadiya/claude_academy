Claude Code is Claude that can do coding work in your project itself, not just talk about it.

In a regular Claude.ai chat, you might copy code in, get a suggestion and paste it back. Claude Code can open your files, change them and run commands directly.


It's an agent, meaning it works in a loop: it takes a step, looks at the result and decides what to do next until the goal is done. For example, if you ask it to fix a bug, it might read the code, edit a file, run the tests and try again if they fail.

Three things to remember:

Limited working memory: this is the "context window." It can't hold everything at once, so it looks for the parts it needs.

You control permissions: terminal and VS Code sessions start in auto mode by default, where it edits files and runs most commands without asking, while a safety check blocks risky-looking actions. 

Switch to Manual mode if you want it to ask first. (The video is out of date on this.)

It can make mistakes: check its work.

it's an agentic coding tool that reads your codebase, edits files, runs commands and connects to external tools.

What Can Claude Code Actually Do?

Here's what that looks like in practice:


Read and understand your codebase. You can ask Claude Code to explain a feature or trace a bug throughout your code.

Edit files across your project. Claude Code can refactor a function and update every file that references it.

Run terminal commands. It can execute your build script, run your tests, install packages, and use the output to decide what to do next.

Search the web. If it needs documentation or the latest API references, it can look that up for you.

Keep three things in mind:

Context window: its working memory is limited, so it searches for what it needs instead of loading everything.

Permissions: you choose how much it asks before acting.

Mistakes: it can get things wrong, so check its work.
