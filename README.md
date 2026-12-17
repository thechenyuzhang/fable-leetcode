# FableCode · Why a passing sample can still fail

Here is a tempting shortcut for **Two Sum**. Check each adjacent pair and return its indices if the sum matches. Try it in the JavaScript or Python editor.

| Step | Case from the [seed data](src/data/problems/batch1.ts) | What the shortcut tells you |
| --- | --- | --- |
| **Run** | `[2, 7, 11, 15]` with target `9` | Indices `[0, 1]` work. |
| **Run** | `[3, 2, 4]` and `[3, 3]`, both with target `6` | The other two visible examples also happen to use neighbors. |
| **Submit** | `[-1, -2, -3, -4, -5]` with target `-8` | The correct indices are `[2, 4]`. The adjacent-pair shortcut misses them. |

That gap is why I would use **Run** while editing and **Submit** to challenge an assumption. Run covers three samples for this problem. Submit checks all ten and saves a verdict in the submission history. A useful next attempt is to remember the positions of previously seen values.

**Local use only.** The [judge](src/lib/judge/) launches child processes with time limits. They retain access to host resources. Run only trusted code on a private instance. Multi-user hosting requires separate isolation.

<details>
<summary>Set up a private practice instance with Node.js and SQLite</summary>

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

</details>

## Practice and authoring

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

Next.js serves the UI and [API routes](src/app/api/). Prisma maps the
[SQLite schema](prisma/schema.prisma). Use `npm run typecheck` to check
the TypeScript project separately from the judge.
