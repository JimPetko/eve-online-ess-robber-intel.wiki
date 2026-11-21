Every page and every API route except the health check needs a signed-in Account. There is no self sign-up. An Admin creates your Account and gives you a temporary password.

## Sign in for the first time

1. Open https://ess-robber-intel.tail719253.ts.net.
2. Enter the username and the temporary password the Admin gave you, and click **Sign in**. Usernames are not case-sensitive.

   ![The sign-in form](images/sign-in.png)

3. The site asks you to choose a new password before it shows anything else. Enter the temporary password as **Current password**, then your new password twice.

   ![The first sign-in asks for a new password](images/first-sign-in-password-change.png)

4. Click **Change password**. The intel table opens.

Every Account must do this once, the first Admin included. Until you do, the API refuses every intel request.

## Password rules

A password you choose must:

- be 12 to 256 characters long,
- not contain your username, in any letter case,
- not be one of the 100 most common long passwords.

A temporary password that an Admin sets needs only 8 characters, because you must replace it at first sign-in.

The site shows the change-password form only at first sign-in. It has no password reset and sends no email. If you forget your password, ask an Admin to delete your Account and create a new one with a temporary password.

## Sessions

- A session ends 30 days after you sign in, however much you use it.
- A session also ends after 7 days without use. The site records use at most once an hour, so this can happen up to an hour early.
- When a session ends, the site shows "Your session has ended. Sign in again."
- Changing your password signs out every other session of your Account.
- **Sign out** at the top right ends the session in this browser.

## Too many wrong passwords

The server counts wrong passwords for 15 minutes:

- After 10 wrong passwords for one username, or 10 from one IP address, the server refuses further tries with "Too many wrong passwords. Try again later." The block lifts as the oldest wrong try leaves the 15-minute window.
- The change-password form counts toward the same limit.
- The count is kept in memory, so a server restart clears it.

If you see "The server is busy checking other passwords. Try again in a moment.", wait a second and try again. The server checks at most 4 passwords at once.

## For Admins

An Admin sees an **Accounts** button next to **Intel** at the top of the page. A Robber does not.

### Create an Account

1. Click **Accounts**.
2. Under **Create an Account**, enter a **Username**: 3 to 32 letters, digits, dots, underscores, hyphens, or single spaces.
3. Enter a **Temporary password** of at least 8 characters.
4. Choose a **Role**: Robber or Admin.
5. Click **Create Account**.
6. Give the person their username and temporary password over a private channel.

The new Account shows **Must change password** until its first sign-in.

![The Accounts panel with a new Robber](images/accounts-panel.png)

### Delete a Robber Account

1. Click **Delete** on the Robber's row.
2. Click **Confirm delete**, or **Cancel** to keep the Account.

![Deleting asks for confirmation](images/delete-confirm.png)

Deleting an Account signs it out at once. Its next request is refused.

No one can delete an Admin, through the panel or the API. An Admin therefore cannot delete itself or another Admin, and an Admin row has no **Delete** button.

### The first Admin

The first Admin is created on the server with a command, not in the browser. See [Running It](Running-It#create-the-first-admin).
