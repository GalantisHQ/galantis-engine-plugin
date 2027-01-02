---
name: test-email-and-whatsapp-with-galantis-engine
description: Test the code that sends email and WhatsApp messages with Galantis Engine, without reaching a person. Use when the user asks to test an email, a sign-in code or an order message, to simulate a bounce, a spam report, a failed delivery or an opt-out, or to write a test for the code that sends. It names the test recipients of Galantis Engine and what a message to each one comes to. Not for an app that sends through another service.
license: MIT
---

# Test a message without reaching a person

Galantis Engine sends email and WhatsApp messages through one API. The call for an email: `await galantis.messages.send({ to, subject, text })`. On WhatsApp: `await galantis.messages.send({ to, text })`.

In a test, never send to the address or the number of a real person. Send to a magic recipient: an address or a name in `to` that stands for no person and decides what the message comes to. The code under test stays as it is, and only `to` is another one.

## By email

- `delivered@test.galantisemail.com`: sent, then delivered.
- `bounced@test.galantisemail.com`: sent, then failed because the receiving server refuses the address.
- `complained@test.galantisemail.com`: sent, delivered, then reported as spam.
- `suppressed@test.galantisemail.com`: refused with `recipient_suppressed`.

To tell your own tests apart, put a label before the `@`: `bounced+order-1001` at the same host ends as `bounced` does. With a sandbox key, an email to any other address throws `validation_failed`, with the rule `magic_recipient_required`.

## On WhatsApp

- `wa:delivered`: sent, then delivered.
- `wa:read`: sent, delivered, then read.
- `wa:failed`: sent, then failed with `contact_unreachable`.
- `wa:template-rejected`: a template fails with `template_unavailable`, and a text is delivered.
- `wa:24h-window-closed`: a text is refused with `whatsapp_window_closed`, and a template is delivered.
- `wa:opted-out`: a template is refused with `consent_revoked`, and a text is delivered.
- `wa:quiet-hours`: held for a minute, then sent and delivered.
- `wa:tapped`: delivered, then the person taps the first of its `buttons` or the first row of its `list`.
- `wa:flow-completed`: delivered, then the person fills in its `flow` with the first choice of each question.

A name with `wa:` that is not in this list is no magic recipient. The sandbox has one template for them:

```js
import { Galantis } from 'galantis'

const galantis = new Galantis()

const message = await galantis.messages.send({
  to: 'wa:opted-out',
  template: { name: 'sandbox_order_update', language: 'en' },
  variables: { 'send.order_number': '#1001' },
})

console.log(message.status) // refused
```

## Without a key, with a key

- Without a key, the package for Node.js, Python or PHP answers for a magic recipient by itself: `simulated` is true in the answer, and nothing leaves the machine. It gives the first answer, `queued` or `refused`, and nothing after it. Go and Ruby need a sandbox key.
- With a sandbox key in `GALANTIS_API_KEY`, the API answers. No message reaches a person, and you can read what came after the first answer.
- With a live key, a message to a magic recipient is simulated all the same.

Leave the key to the user: never ask for its value, print it or open the file it stands in.

## Test a refusal

A refused message throws nothing, so test the answer. Save this as `refusal.test.js` and run it with `node --test`:

```js
import assert from 'node:assert/strict'
import { test } from 'node:test'
import { Galantis } from 'galantis'

const galantis = new Galantis()

test('an address that is stopped gets no email', async () => {
  const message = await galantis.messages.send({
    to: 'suppressed@test.galantisemail.com',
    subject: 'Your order 1001 is packed',
    text: 'Hi Ada, your order 1001 leaves today.',
  })
  assert.equal(message.status, 'refused')
  assert.equal(message.decision.reason, 'recipient_suppressed')
})
```

In the project, call its own function with that address in place of `galantis.messages.send`, and check what the app does next: it goes on, it tells the user what happened, and it tries no other address or number of this person.

## Test what comes after

Wait for the end of a message with its id. This needs a key with full access:

```js
import { Galantis } from 'galantis'

const galantis = new Galantis()

const { id } = await galantis.messages.send({
  to: 'bounced@test.galantisemail.com',
  subject: 'Your order 1001 is packed',
  text: 'Hi Ada, your order 1001 leaves today.',
})
const message = await galantis.messages.wait(id)

console.log(message.status) // failed
```

- With a key that can only send, `wait` throws `forbidden` after the message left.
- On WhatsApp, `wa:failed` ends the same way.
- An email that is reported as spam stays `delivered`. The report comes to your webhook, as the event `message.complained`.
- A tap and a filled-in form come to your webhook too, as `message.received`.
- When `wait` ends with `wait_timed_out`, the message can still arrive: wait again with the same id, and do not send it again. `wa:quiet-hours` takes longer than `wait` waits, so give it a longer `timeout`: `wait(id, { timeout: 120_000 })`.

`category` may be left out for a magic recipient. Add it before the program sends to a real person with a live key.
