
A skill is a set of instructions you write once, so you don't have to keep repeating them to Claude.

Think of a recipe card. You write down how you like something done, and Claude pulls out the card when the job comes up.

How it works

It's a text file called SKILL.md.
It has a description that says when to use it.

Claude reads your request, and if it matches the description, it follows the instructions.

You can also run it yourself by typing /name.

Example: You save a skill describing how your team reviews code. Later you say "review this PR," and Claude follows your checklist.

Where to keep it

Just for you: .claude/skills in your home folder. It works in all your projects.

For your team: .claude/skills in the project folder. Anyone who clones the project gets it.

Skill or CLAUDE.md?

CLAUDE.md is loaded in every conversation. Use it for rules that always apply.

A skill loads its full instructions only when needed. Use it for specific tasks, so it doesn't crowd Claude's memory (the context window).

In short: if you've explained the same thing to Claude several times, turn it into a skill.

