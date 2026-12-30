
CLAUDE.md is a note about your project that Claude Code reads every time you start a session. Without it, Claude has to figure your project out again each time. It's like giving a new teammate a short welcome sheet.

What to put in it

What the project is built with (for example, Next.js and Tailwind)

Commands, such as how to run tests

Your preferences, such as "use 2-space indentation"

Where it lives

In your project's main folder: shared with your team

In your personal configuration folder: just for you, across all your projects
Tips

Keep it short. Add what you find yourself correcting again and again.

Run /init to have Claude write a first draft for you, then cut what you don't need.

There's actually a hierarchy of memory files depending on who they're for:

Project-level CLAUDE.md lives in the root directory of your project. Shared with the team.

User-level CLAUDE.md lives in your configuration folder. This one is just for you and applies across all your projects. Put your personal preferences here.


Why CLAUDE.md file ?
- /init to generate the CLAUDE.md file
- It is initiate everytime while we start the session of the claude code
- It has two different way to handle 
I. Project-level CLAUDE.md 
II. User-level CLAUDE.md
- commands and code style 
- Add the assumption , project rules and dependancy of project and implemented feature list 
- Use reference doc for your project 
like database connnection Info @docs/database.md  ---> Give the ref. to cluade for the document 




