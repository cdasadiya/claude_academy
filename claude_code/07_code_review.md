
This lesson, Code review, says to check Claude's code changes twice before keeping them. Claude's summary can be true and still leave things out.

Look yourself. Run /diff to see which lines were added or removed. Watch for changes you didn't ask for, weakened tests, and new packages or hard-coded values (like a key written into the code).

Get a second opinion. Run /code-review. In the terminal, it reviews with fresh eyes, without your session's history. In the desktop app or on the web, run /clear first.
Sort what it finds.

Fix now: real and important. Ask Claude to show proof, such as test output.

Ask why: you're not sure it's right.

Leave it: real but small, so save it for later.

If the whole change is wrong, /rewind undoes Claude's file edits, though not changes made only by shell commands, such as a package install.

Think of it like proofreading: you reread your own letter, then ask someone who didn't write it to read it too.




