# FableCode · A local coding practice desk

Write a solution in JavaScript or Python, run visible cases, then submit
against the full suite. The same workspace lets you design a problem and
check a reference solution against your own examples.

For a first exercise, open **Two Sum**. The pair `[2, 7]` totals 9 in
`[2, 7, 11, 15]`. The expected return value is `[0, 1]` because the caller
needs indices. Try the duplicate case `[3, 3]` next. Both numbers
have the same value, but the answer still needs two distinct positions.
See [the original tests](src/data/problems/batch1.ts).

## Set up a private practice instance

Use Node.js 20+ and make `python3` available for the Python judge. From a
fresh clone, create a local `.env` from [.env.example](.env.example).
This command generates a unique signing key and refuses to overwrite an
existing file.

```sh
node -e "const fs=require('node:fs'); const key=require('node:crypto').randomBytes(32).toString('hex'); fs.writeFileSync('.env',fs.readFileSync('.env.example','utf8').replace('AUTH_SECRET=', 'AUTH_SECRET='+key),{flag:'wx',mode:0o600})"
npm ci
npm run db:push
npm run db:seed
npm run dev -- --hostname 127.0.0.1
```

Open [the problem list](http://127.0.0.1:3000/problems). If upgrading an
older checkout, replace the shared development key with your own value
before signing in again. Signing needs at least 32 bytes. Do not commit
`.env`. [Seeding](prisma/seed.ts) replaces test cases for matching slugs
in the selected database, so use a disposable local SQLite database.

## What the two buttons do

| Action | Cases | Result |
| --- | --- | --- |
| Run | Visible samples | Feedback while editing |
| Submit | Full suite | Verdict and submission history |

The [seed batches](src/data/problems/) cover 15 problems with 157 cases.
The judge supports exact, unordered and floating-point comparisons.
The first failing case can explain a wrong answer. Timeouts, runtime
errors and compilation failures are separate verdicts. A passing solution
establishes agreement with these cases only.

The Monaco editor keeps per-problem, per-language drafts in local storage.
The submission panel records previous code, language, runtime and verdict.
Browsing, running a sample and submitting are available without an account.
Sign in to track progress or visit `/problems/new` to write a problem.
Authoring requires 3 to 30 cases and a reference run. The [identifier
rules](src/lib/identifiers.ts) are shared across both languages.

## Boundaries and checks

Next.js serves the UI and [API routes](src/app/api/). Prisma maps the
[SQLite schema](prisma/schema.prisma). Use `npm run typecheck` to check
the TypeScript project separately from the judge.

**Run only code you trust.** The [judge](src/lib/judge/) launches local
child processes with time limits. They can still access host resources.
Keep the server private and avoid running other people's submissions on
your workstation. The app needs a separate isolation boundary before
multi-user hosting.
