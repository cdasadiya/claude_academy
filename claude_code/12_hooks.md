
A hook is a command that Claude Code runs automatically when a certain thing happens. 

It's like a motion-sensor light: you set it up once, and it switches on whenever the sensor is triggered.

Why not just ask Claude? An instruction in CLAUDE.md, such as "format my code after editing," is a request 

that Claude will usually follow. A hook runs every time its event happens.

You choose three things in settings.json:

When it runs (the event), for example before or after Claude uses a tool

Which tools it applies to (the matcher, which is optional)

What command to run

Two common examples:

Tidy up after edits: a PostToolUse hook runs a code formatter after Claude successfully edits or writes a file.

Stop risky actions: a PreToolUse hook checks an action before it happens. If your script exits with code 2, the action is blocked and Claude is told why, using your script's error message.

One catch: a hook only fires on the event and tools you set it up for. If Claude changes a file with a shell command like sed, an edit hook won't run.

Rule of thumb: if something should happen, ask in a prompt or CLAUDE.md. If it must happen, use a hook.

How They Work

Hooks are configured in your settings.json. You pick an event, optionally set a matcher for which tools it applies to, and provide a command to run. Some of the most common events are:


PreToolUse — runs before a tool call

PostToolUse — runs after a tool call succeeds

PostToolUseFailure — runs after a tool call fails

UserPromptSubmit — runs when you submit a prompt, before Claude processes it

Stop — runs when Claude finishes responding

Notification — runs when Claude sends a notification


Recap

Hooks give you deterministic control over Claude Code's behavior. 

Use PostToolUse for auto-formatting and logging, and add PostToolUseFailure to log failed calls too. 

Use PreToolUse to block dangerous operations. 

Configure them in settings.json and view them with /hooks. And check them into your repo so your team gets them too.


If something needs to happen every time without fail, don't put it in a prompt. Put it in a hook.



