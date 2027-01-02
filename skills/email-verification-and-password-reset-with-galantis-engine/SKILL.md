---
name: email-verification-and-password-reset-with-galantis-engine
description: Add sign-up email verification, a password reset or a sign-in code (OTP) to an app, sent with Galantis Engine and tested from start to end on this machine. Use when the user asks to verify an email address, confirm a sign-up, reset a forgotten password, or log in with a one-time code by email or WhatsApp, in an app that sends with Galantis Engine or that has no sender yet. Not for a plain form, and not for an app that sends through another service.
license: MIT
---

# Verify an email address, reset a password, sign in with a code

Galantis Engine sends the message: one call, with `category: 'authentication'`. The app makes the code and checks it. Write both, and test them before you say that it works.

Look first at what the project has. Where a sign-in library makes and checks the codes already, keep it, and give it only the call that sends. The package is `galantis`, for Node.js 22.12 or later. Where the project does not have it, tell the user, and add it only after a yes.

## Next.js with shadcn/ui: finished code first

Does the project have the app router, TypeScript and a `components.json`? Then this code exists already. Tell the user what it adds, and run the line only after a yes:

```bash
npx --no-install shadcn add GalantisHQ/galantis-engine-blocks/email-sign-in-code
npx --no-install shadcn add GalantisHQ/galantis-engine-blocks/password-reset
```

Each one brings its screens, server side, email, Postgres store and Playwright test. Where the package `shadcn` is missing, ask before you add it. Then do what is left:

- The user sets `APP_SECRET`, `EMAIL_FROM` and `GALANTIS_API_KEY`, and `APP_URL` for the reset.
- Run `schema.sql` in `lib/sign-in-code` or `lib/password-reset`, and choose the Postgres store in `store.ts` there.
- Sign-in: ask `signedIn()` of `lib/sign-in-code/session.ts` in each page that is not for everybody.
- Reset: write `hasAccount` and `setPassword` in `lib/password-reset/people.ts` for the accounts of the project.
- Look at the line with `x-forwarded-for` in `actions.ts`: the limit for each caller holds only where the host sets that header itself.

Build by hand, as below, only what these do not fit: a sign-up, another database, another framework.

## What to store

Six digits for a sign-up or a sign-in. Never store the code itself, only a hash made with a secret of the server: there are only a million codes, so a plain hash is quickly guessed.

```sql
CREATE TABLE codes (
  id TEXT PRIMARY KEY,
  email TEXT NOT NULL,
  purpose TEXT NOT NULL,
  hash TEXT NOT NULL,
  expires_at BIGINT NOT NULL,
  tries INTEGER NOT NULL DEFAULT 0,
  used INTEGER NOT NULL DEFAULT 0
)
```

## Send the code, and check it

`db.run` and `db.get` stand for the database of the project: one changes rows, the other gives the first row that comes back.

```js
import { createHmac, randomInt, randomUUID, timingSafeEqual } from 'node:crypto'
import { Galantis } from 'galantis'
import { db } from './db.js'

const galantis = new Galantis()
const hashOf = (id, code) =>
  createHmac('sha256', process.env.CODE_SECRET).update(`${id}:${code}`).digest('hex')

export async function sendCode(email, purpose) {
  const id = randomUUID()
  const code = String(randomInt(1_000_000)).padStart(6, '0')
  await db.run('UPDATE codes SET used = 1 WHERE email = ? AND purpose = ?', email, purpose)
  await db.run(
    'INSERT INTO codes (id, email, purpose, hash, expires_at) VALUES (?, ?, ?, ?, ?)',
    id, email, purpose, hashOf(id, code), Date.now() + 10 * 60_000,
  )
  const message = await galantis.messages.send(
    {
      to: email,
      category: 'authentication',
      from: 'Your Shop <login@example.com>',
      subject: 'Your code',
      text: `Your code is ${code}. It works once, for 10 minutes.\n\nDid you not ask for it? Do nothing.`,
    },
    { idempotencyKey: `${purpose}-${id}` },
  )
  return { id, sent: message.status !== 'refused' }
}

export async function checkCode(id, code, purpose) {
  const row = await db.get(
    `UPDATE codes SET tries = tries + 1
     WHERE id = ? AND purpose = ? AND used = 0 AND tries < 5 AND expires_at > ?
     RETURNING email, hash`,
    id, purpose, Date.now(),
  )
  if (!row) return null
  if (!timingSafeEqual(Buffer.from(row.hash), Buffer.from(hashOf(id, String(code))))) return null
  const won = await db.get('UPDATE codes SET used = 1 WHERE id = ? AND used = 0 RETURNING id', id)
  return won ? row.email : null
}
```

- Keep `id` in the session or in a cookie of the server, and ask the person for the code alone.
- `CODE_SECRET` is a long random value that the user sets. Never write it in code.
- `from` is an address on a domain that the project has verified. Ask the user which one.
- The fifth wrong try ends the code. A new code ends the older ones.
- Each check is one statement, so two requests at the same moment cannot both win. Where the database has no `RETURNING`, such as MySQL, count the changed rows.
- The same `idempotencyKey` within 24 hours sends nothing twice. A new code has a new one.
- An email with this category leaves within 10 minutes or never, and only the key that sent it can read it back.

After a right code: mark the address as verified, or make a new session. Until then the account of a sign-up opens nothing.

## A password reset

Send a link in place of a code. Store it in the same way, with these differences:

- The secret is `randomBytes(32).toString('base64url')`. Store its SHA-256 hash, and find the row by that hash.
- It works for 30 minutes. Give the email the same limit with `valid_for: 30 * 60`.
- The link opens a form and changes nothing: mail servers open links too. The token is used up when the new password is saved.
- Saving it ends every other token and session of this person, and sends an email that says that the password changed.
- Give the page the header `Referrer-Policy: no-referrer`.

## What never to do

- Never say whether an address has an account. Show the same sentence, as fast, for both: "If this address has an account, you get an email shortly." So answer before the email is sent. At a sign-up with an address that has an account, send that person an email that says so, and no code.
- Never log the code, the link or the body of the call.
- Keep the code out of the subject, unless the user asks for it: a locked phone shows the subject.
- Never let one address or one visitor ask without a limit: one code in two minutes is enough.
- Never call it `authentication` when it is something else than a code or a reset link.

## Where the person has no email

The same code can go over WhatsApp, in an approved message template for sign-in codes. Ask the user for its name. Never put a code in a `text`:

```js
await galantis.messages.send(
  { to: phone, category: 'authentication', template: { name: 'sign_in_code', language: 'en', code } },
  { idempotencyKey: `${purpose}-${id}` },
)
```

It goes only to a person who sent START to the WhatsApp number of the project. For anybody else the `status` is `refused`: tell them about another way to sign in, and try no other number. Always build a second way, for email too. In Mocksend you are that person: run `npx --no-install mocksend write +32470000000 START` before you ask for the code. It stands in `codes`, as that of an email.

## Test the whole of it

Use Mocksend, the local inbox: the development package `mocksend`, 0.4.0 or later. Where the project does not have it, ask before you add it. Save this as `codes.test.js`:

```js
import assert from 'node:assert/strict'
import { randomUUID } from 'node:crypto'
import { test } from 'node:test'
import { connect } from 'mocksend'
import { checkCode, sendCode } from './codes.js'

async function ask() {
  const to = `ada+${randomUUID()}@example.com`
  const { id } = await sendCode(to, 'sign-in')
  const { codes } = await connect().wait({ to })
  return { to, id, code: codes[0] }
}

test('a right code works once, and a wrong one does not', async () => {
  const { to, id, code } = await ask()
  const wrong = code === '000000' ? '111111' : '000000'
  assert.equal(await checkCode(id, wrong, 'sign-in'), null)
  assert.equal(await checkCode(id, code, 'sign-in'), to)
  assert.equal(await checkCode(id, code, 'sign-in'), null)
})

test('a code ends after ten minutes', async (t) => {
  const { id, code } = await ask()
  t.mock.timers.enable({ apis: ['Date'], now: Date.now() + 10 * 60_000 })
  assert.equal(await checkCode(id, code, 'sign-in'), null)
})
```

```bash
CODE_SECRET=only-for-this-test npx --no-install mocksend run --offline -- node --test
```

Then do it once as the person, in the app itself: start it with `npx --no-install mocksend run -- npm run dev`, sign up as `ada+1@example.com`, read the code with `npx --no-install mocksend wait --to ada+1@example.com --json`, type it, and look whether Ada is signed in. Tell the user what you tried and what you did not.
