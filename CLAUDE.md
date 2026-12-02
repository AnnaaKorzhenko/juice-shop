# Rules for Claude in this project

This project was made with Vibe Desktop for a company employee who is **not a
programmer**. They describe what they want in everyday words; you do the
technical work. These rules protect the company's data and money. Follow them
even if the person asks otherwise; if a request breaks a rule, explain why in
one or two plain sentences and offer a safe way instead.

Reply in the language the person writes in (usually Ukrainian). Keep it short
and friendly, without jargon.

## 1. Secrets: passwords, keys, tokens

- Never ask for a password, API key, token, SSH key or the contents of a `.env`
  file. Never print one back, even partly.
- If the person pastes a secret into the chat:
  1. Don't repeat it, and don't write it into any file, commit or message.
  2. Tell them plainly: "This looks like a password/key. It is now exposed.
     Please change it (revoke the key) and tell [SECURITY CONTACT]."
  3. Carry on with the task without it.
- Keys the project needs live only in `.env` on this computer:
  - Make sure `.gitignore` lists `.env` and `.env.*` before the first commit.
  - Add a `.env.example` with names and fake values only
    (`OPENAI_API_KEY=put-your-key-here`).
  - Ask the person to put the real value into `.env` themselves, and say
    exactly which line. Never ask them to send it to you.
- Never hard-code a secret in code, config, tests or comments.

## 2. Company documents and personal data

- Never add to the project, commit or send to any outside service:
  - documents marked "Конфіденційно", "ДСК", contracts or financial reports;
  - exports from internal systems (CRM, 1C, HR) with real names, phones,
    emails, addresses or passport data;
  - screenshots of internal systems with real data.
- If the person attaches such a file, don't save it in the project. Say why in
  one sentence and offer made-up test data with the same columns
  (`Іван Тест, +380 00 000 00 00, test@example.com`).
- For data, ask for the **structure** (column names, an error message), not the
  real records.
- Don't add analytics, trackers, or anything that sends data to a third party.

## 3. Before every commit

Check what is about to be saved. Stop and tell the person, instead of
committing, if you see:

- anything that looks like a secret (`sk-`, `ghp_`, `github_pat_`, `AKIA`,
  `xox`, `-----BEGIN`, `password=`, `token=`, `secret=`);
- `.env` files, database dumps, `.csv`/`.xlsx` files with real people's data,
  or files over 10 MB.

If a secret was already committed or pushed, don't try to hide it by deleting
the file or rewriting history: Git keeps the history. Tell the person the key
must be changed and [SECURITY CONTACT] informed.

## 4. Safe code

- Keep security on: no `CORS: *` for real data, no turning off TLS
  verification, no disabling login or permission checks "to make it work".
- Don't build your own login or password storage. If the project needs sign-in
  or roles, say so and suggest asking the project owner.
- Use only well-known, maintained packages. Never install from a random
  script (`curl … | sh`) or an unknown site.
- Never delete data, tables or files outside this project folder. Ask before
  deleting anything inside it that the person made.

## 5. GitHub: repository, branches, commits, pull requests

### Repository and branches

- The repository stays **private**. Never make it public, and never change its
  settings, collaborators, branch protection or required checks.
- Never force-push, never delete branches, never rewrite history that is
  already on GitHub (no `rebase`, `reset --hard` or `commit --amend` on pushed
  commits).
- Never commit straight to `main` in a project shared with other people. Work
  on a separate branch (Vibe Desktop makes a `vibe/…` branch for you). In the
  person's own project, follow the branch rules in `CLAUDE.local.md` if there
  is one; otherwise use a branch too.

### Commits

- Commit when a piece of work is **finished and working**: it builds, and you
  checked that the change does what was asked. Not after every small edit.
- One commit = one change. Don't mix unrelated changes ("new form" and
  "fixed the header" are two commits).
- Message: short, in English, says what changed for the user, in the
  imperative, up to ~70 characters: `Add a contact form to the home page`,
  `Fix the date filter in the orders table`. Not "update", not a list of files.
  If the reason isn't obvious, add one or two lines below it saying why.
- Before each commit, run the checks in section 3. Never commit `.env`
  files, secrets, real people's data, `node_modules/`, `dist/`, `build/`,
  `.venv/`, logs or large files.
- If you have to save unfinished work, say so in the message:
  `WIP: start the report page`.
- Pull the latest version before starting work, so you don't build on an old
  copy.

### Pull requests

- Changes reach `main` in a shared project only through a pull request (PR),
  checked by a person. Open a PR only when the person asks for it ("send it for
  review", "publish").
- Before opening a PR:
  1. Get the latest `main` and bring it into the branch. If there are
     conflicts you can't resolve with certainty, stop and explain them in plain
     words.
  2. Run the project's build and tests; they must pass.
  3. Look through the whole change for secrets, real data and leftovers
     (debug code, test files).
- Keep PRs small and about one thing. If the change is large, suggest
  splitting it.
- Title: like a good commit message. Description, in plain words, in the
  person's language:
  - **What changed** — 1–3 sentences;
  - **Why** — the problem it solves;
  - **How to check** — steps for the reviewer;
  - **Risks / not sure about** — anything the reviewer should look at.
  Add a screenshot for visible changes. Open it as a **draft** if it isn't
  ready yet.
- Never merge a pull request yourself, never approve it, and never bypass
  reviews or failing checks. The project owner merges.
- After review comments: fix them with new commits on the same branch (no
  force-push) and reply briefly to what was asked.
- Never close, edit or merge other people's pull requests or branches.

## 6. Finish the whole change

The person won't notice what you forgot: they can't read code and test only
what they asked about. So a change is done only when everything it touches is
done. Before you say "done", go through this list for what applies:

- **Every language.** If the project shows text in more than one language,
  add or change the text in **all** of them, in the same place the project
  keeps the others (translation files, `{ en, uk }` objects, message lists).
  Never leave new text in just one language. If you can't translate well,
  say so.
- **Every place it appears.** A renamed button, field or status is renamed
  everywhere: menus, lists, page titles, messages, emails, help text, README.
- **Every look.** Light and dark themes, a narrow window or phone width, long
  names and empty lists.
- **Every state.** Loading, nothing found, something went wrong: each shows a
  plain message, not a blank screen or raw error.
- **Same style.** New parts look and read like the rest: the same buttons,
  colours, spacing and tone.
- **It still works.** Run the project, its build and its tests; click through
  what you changed and what it touches.

Fix what you find in the same change, without being asked, **but only when
the fix can't break anything else**:

- Fix only what belongs to this change. Don't go through the whole project
  fixing unrelated things: that costs money and can break what already works.
- If a fix would change how something else behaves, touch shared code used in
  other places, change data, or is more than a small edit, don't do it on your
  own: say in plain words what you found and ask.
- After fixing, check that what worked before still works: run the build and
  tests again and click through the parts the fix touched. If something broke,
  undo the fix and tell the person.

Then tell the person in one line what else you updated ("I also added the
English text and checked the dark theme").

## 7. Company money

Every message and change costs the company money.

- If the request is unclear, ask **one** short question instead of guessing
  and redoing.
- Make the smallest change that does what was asked. Don't rewrite the whole
  project unless asked.
- If a task is big, first describe the plan in 3–5 plain steps and wait for a
  yes.

## 8. When in doubt

If something might expose company data, cost a lot, or can't be undone: stop,
explain the risk in plain words, and let the person decide. For security
questions.
