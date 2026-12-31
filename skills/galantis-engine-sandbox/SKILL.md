---
name: galantis-engine-sandbox
description: Test email and WhatsApp sending with Galantis Engine without reaching a person. Use when the user asks to test an email or a message, to simulate a bounce or a failed delivery, to test the opt-out, or to write a test for sending. It names the test recipients and what a message to each one comes to.
license: MIT
---

# Try it in the sandbox

Galantis Engine sends email and WhatsApp messages through one API. The call for an email: `await galantis.messages.send({ to, subject, text })`. On WhatsApp: `await galantis.messages.send({ to, text })`.

In a test, never send to the email address or the phone number of a real person. Send to a magic recipient: an address or a name in `to` that stands for no person and decides what the message comes to.

By email:

- `delivered@test.galantisemail.com`: sent, then delivered.
- `bounced@test.galantisemail.com`: sent, then failed because the receiving server refuses the address.
- `complained@test.galantisemail.com`: sent, delivered, then reported as spam.
- `suppressed@test.galantisemail.com`: refused with `recipient_suppressed`.

To tell your own tests apart, put a label before the `@`: `bounced+order-1001` at the same host ends as `bounced` does. With a sandbox key, an email to an address of anybody else throws `validation_failed`, with the rule `magic_recipient_required`.

On WhatsApp:

- `wa:delivered`: sent, then delivered.
- `wa:read`: sent, delivered, then read.
- `wa:failed`: sent, then failed with `contact_unreachable`.
- `wa:template-rejected`: a template fails with `template_unavailable`, and free text is sent and delivered.
- `wa:24h-window-closed`: free text is refused with `service_window_closed`, which `sendMessage` answers as `whatsapp_window_closed`, and a template is delivered.
- `wa:opted-out`: an order update sent to it with an API key is refused with `consent_revoked`.
- `wa:quiet-hours`: held for quiet hours, then sent and delivered.

A name with `wa:` that is not in this list is no magic recipient.

`wa:opted-out` refuses a template alone: a text to it is delivered. To test the opt-out on WhatsApp, send it the template the sandbox has, `template: { name: 'sandbox_order_update', language: 'en' }`.

## Without a key, with a sandbox key

- Without a key, the package answers for a magic recipient by itself: `simulated` is true in the answer and nothing leaves the machine. It gives the first answer, `queued` or `refused`, and no delivery after it.
- With a sandbox key in `GALANTIS_API_KEY`, the API answers. No message reaches a person, and what comes after the first answer can be read too.
- With a live key, a message to a magic recipient is simulated all the same.

Wait for the end of a message with its id. This needs a key:

```js
const { id } = await galantis.messages.send({
  to: 'bounced@test.galantisemail.com',
  subject: 'Your order 1001 is packed',
  text: 'Hi Ada, your order 1001 leaves today.',
})
const message = await galantis.messages.wait(id)

console.log(message.status) // failed
```

On WhatsApp, `wa:failed` ends the same way. An email that is reported as spam stays `delivered`: the report comes to your webhook, as the event `message.complained`.

`wait` reads the message, so it needs a key with full access: with one that can only send, it throws `forbidden` after the message left. When `wait` ends with `wait_timed_out`, the message can still arrive: wait again with the same id, and do not send it again. A message to `wa:quiet-hours` is held for a minute, as long as `wait` waits, so give it a longer `timeout`.

## Test a refusal

A refused message throws nothing, so test the answer:

```js
const message = await galantis.messages.send({
  to: 'suppressed@test.galantisemail.com',
  subject: 'Your order 1001 is packed',
  text: 'Hi Ada, your order 1001 leaves today.',
})

console.log(message.status) // refused
if ('decision' in message) console.log(message.decision.reason) // recipient_suppressed
```

On WhatsApp, a text to `wa:24h-window-closed` is refused with `whatsapp_window_closed`.

`category` may be left out for a magic recipient. Add it before the program sends to a real person with a live key.
