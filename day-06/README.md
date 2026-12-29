# Day 6 - Ute av syne, ute av sinn

**Solved**: 27 December 2026

**Category**: Source Code Analysis, Digital Forensics

The agents had managed to get their hands on a program used by SPST to exchange secret messages. They had also narrowed the password down to three possibilities: "rake krumkaker", "mislykket julebakst" and "brente pepperkaker".

There was also another layer of protection too, because of course there was.

## Investigation

I started by opening the folder I downloaded in VS Code and read the `readme.md` and `package.json` files and also looking at the contents of the `src` folder, just so I could get a general idea of what I was working with. 

I actually recognized quite a bit of the project structure from a recent group project at university where we used React and Vite. 

Following the instructions in the README, I ran:

```bash
npm install
npm start
```

I then opened `http://localhost:5173` in my browser.

### Access granted. Or?

The correct password turned out to be `mislykket julebakst`.

![Access granted](screenshots/access-granted.png)

Access granted, but the database was unavailable which was expected considering the email had already warned me about an additional layer of protection. "Databasen er ikke tilgjengelig" was not giving me a whole lot to work with though. I could have started digging through the source code straight away, but I figured I might as well check the browser console first to see if it could give me a better idea of where to start.

![Console error](screenshots/console-error.png)

The console gave me an `OperationError`. Looking at the [stack trace](https://developer.chrome.com/docs/devtools/console/reference#view-stack-traces), which is basically a history of the function calls leading up to an error, I could see that the error occurred in a function called `decryptDatabase()`.

So the application had accepted my password, but something was going wrong during decryption.

### Looking at the source code

Looking at the source code I recognized both AES and SQLite from previous challenges. This time the application used AES-GCM, while on day 4 it was AES-CBC. I also came across something called PBKDF2, which I learned is a way of [deriving a cryptographic key](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/deriveKey) from a password.

Since PBKDF2 derives a key from a password, I wanted to understand where that password came from in the first place.

So looking more into the code I noticed that the database password was imported from database-config.ts, which had what I thought was safe to assume was a placeholder.

```ts
export const databasePassword = 'hemmelig_nøkkel_her';
```

### Checking the Git history

When I first opened the folder in VS Code I noticed that quite a few files were marked with an M (modified), and there was a little 9 on the source control icon. I didnt think too much of it at first, but I then realized that the project actually came with its Git history.

```bash
git --no-pager log --oneline
```

(`--no-pager` just prints the whole list at once, instead of making you scroll through it page by page)

Most of the commit messages were related to things like the design, logo and colour themes. And then there was one called "Liten opprydning" (a little clean-up).

```bash
git show 3cac9ee
```

```diff
-export const databasePassword = 'temmelig_hemmelig_1234';
+export const databasePassword = 'hemmelig_nøkkel_her';
```

What I found interesting about this commit in particular was that it documented a change to the database configuration. The original password had been replaced with a placeholder, but the earlier version was still there in the Git history. And I would say there is a slight difference between cleaning something up and actually getting rid of it. 

So the next thing I did was put the original password  back into `database-config.ts`, saved, refreshed the oage and entered the `mislykket julebakst` password again. And now it worked and I got the flag. 

![The flag](screenshots/flag.png)

`PST{historien-avslører-alt}`

![Flag submission](screenshots/flag-submission.png)

## Reflection

I have used Git quite a bit during my studies, but mostly with the mindset that if I mess something up I can always go back to an earlier version. I had not really givent it nearly as much thought as to how that exact same functionality could become a security issue. 

Imagine accidentally committing an API key, realizing your mistake five minutes later, removing it and thinking you are good to go. Well... the previous version is still there.

Something I will definitely be more conscious of in my own projects is what I actually commit in the first place. And if I ever do accidentally expose a secret, the right move is to revoke or rotate it, even if I have already removed it from the code. [GitHub's own documentation](https://docs.github.com/en/code-security/tutorials/remediate-leaked-secrets/remediating-a-leaked-secret) says the same.

## Tools used

- VS Code
- npm
- Browser Developer Tools
- Git

## Methods used

- Source code analysis
- Error analysis
- Version history analysis
- Hypothesis testing

## Resources

- [What is Git?](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F) (Pro Git)
- [Remediating a leaked secret in your repository](https://docs.github.com/en/code-security/tutorials/remediate-leaked-secrets/remediating-a-leaked-secret) (GitHub Docs)
- [Console features reference](https://developer.chrome.com/docs/devtools/console/reference) (Chrome DevTools)
- [SubtleCrypto: deriveKey()](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/deriveKey) (MDN Web Docs)





