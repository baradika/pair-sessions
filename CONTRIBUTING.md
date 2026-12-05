# Contributing a session

1. Create a branch: `git checkout -b session/<date>`
2. Copy the template: `cp sessions/TEMPLATE.md sessions/<YYYY-MM-DD>.md`
3. Fill it in.
4. Commit using a co-author trailer so both participants get credit:

   ```
   git commit -m "session: <topic>

   Co-authored-by: baradika <137510281+baradika@users.noreply.github.com>"
   ```

   The trailer must be in the **last block** of the message, after a blank line, and the email must be linked to the co-author's GitHub account.
5. Push and open a pull request.
