
Your first prompt is about asking Claude Code for what you want, and deciding how much it can do without checking with you.

1. Describe what you want clearly. Talk to it normally, but include details. "Add a dark mode toggle in the header, with colors that contrast well with my light theme" is better than "add dark mode."

2. Choose how closely to supervise. Press Shift + Tab to switch modes:

Mode	In plain terms
Manual	Asks before editing files or running commands (some read-only commands don't need permission)
Accept edits	Edits files and runs common file commands without asking. On your computer, other commands ask as in Manual.
Auto (default in terminal sessions)	Works without routine prompts, while a safety check screens most actions
Plan	Researches and proposes a plan before building
3. Use Plan mode for bigger changes. It's like asking a builder for a blueprint first: you can fix mistakes before the work starts. Claude is told not to edit your source files while planning, but commands it runs can still change files.

Try it: open a project you know, switch to plan mode, and ask for one small change. Check that the plan names the files you expected before you accept it.



