# Galantis Engine for coding agents

[Set up with an agent](https://www.galantis.com/engine/messaging/guides/set-up-with-an-agent) · [Documentation](https://www.galantis.com/engine/docs) · [Get an API key](https://console.engine.galantis.com/sign-up)

Four skills that teach your coding agent to work with [Galantis Engine](https://www.galantis.com/engine), one API for email and WhatsApp. Ask for a sign-up with email verification, a password reset or an order update on WhatsApp. Your agent writes the code, tests it without reaching a person, and finds out why a message failed or was refused.

They work in Claude Code, Codex, Copilot, Cursor, Gemini CLI and any other agent that reads skills.

## Install

In Claude Code, add this repository as a marketplace, then install the plugin:

```text
/plugin marketplace add GalantisHQ/galantis-engine-plugin
/plugin install galantis-engine@galantis
```

For every other agent, [our page for agents](https://www.galantis.com/engine/agents) says how to add them.

Start a new session afterwards, so that your agent sees the skills.

## Ask it

- "Add sign-up with email verification to this app, and write the tests."
- "Add a password reset with Galantis Engine."
- "Tell the customer on WhatsApp that the order left."
- "Write a test that sends an email to an address that refuses it."
- "What does my app do when a person opted out? Test it."
- "This call throws validation_failed. What is wrong?"

## The skills

- `send-email-and-whatsapp-with-galantis-engine`: the one call that sends, by email or on WhatsApp, and what a message to a real person needs beside it. For Node.js, Python, PHP, Go and Ruby. The mailers of Rails, Laravel, Symfony and Django stay as they are.
- `email-verification-and-password-reset-with-galantis-engine`: sign-up verification, password resets and sign-in codes. What to store, what never to show, and the tests: a right code, a wrong one, one that ended and one that is used twice.
- `test-email-and-whatsapp-with-galantis-engine`: recipients that stand for no person, so you can try a delivery, a bounce, a spam report, an opt-out and a refusal.
- `fix-galantis-engine-errors`: how to read an error or a refusal, and what to do about each code.

## What you need

For a first try, nothing. Without an account and without a key, the package `galantis` for Node.js, Python or PHP answers for test recipients such as `delivered@test.galantisemail.com`, and nothing leaves your machine.

To send to people, you need an account and an API key of [Galantis Engine](https://www.galantis.com/engine). 5,000 messages a month are free, without a card. To send email from your own address, you also need a domain you can add DNS records to. A WhatsApp message that you send first goes only to a person who said yes to it.

## What it runs, and what it sends

- The plugin runs nothing on your machine: no hook, no script, no install.
- It connects to nothing by itself, and it keeps nothing.
- The skills hold all that your agent follows. They tell it to open no page, to install nothing by itself, and to read an error of the API out to you before it acts.
- Your agent reads the skills and writes code that uses the package `galantis`. When you run that code with your own API key, it sends the message, with its recipient and its text, to `api.engine.galantis.com`.
- The skills tell your agent to leave your API key alone: never to print it, never to write it in code and never to open the file it stands in.

Our [privacy policy](https://www.galantis.com/engine/legal/privacy-policy) and [terms](https://www.galantis.com/engine/legal/terms-of-service) say the rest.

## When something goes wrong

- A message failed or was refused: paste the error or the answer, and ask what to do about it.
- Anything else: [www.galantis.com/engine/contact](https://www.galantis.com/engine/contact) or support@galantis.com.

## Documentation and help

- [Documentation](https://www.galantis.com/engine/docs) and [every error with its fix](https://www.galantis.com/engine/messaging/errors)
- Questions: support@galantis.com, or [an issue on GitHub](https://github.com/GalantisHQ/galantis-engine-plugin/issues)

## License

[MIT](LICENSE). Galantis is a trade name of DigiFist BV, Antwerp, Belgium. WhatsApp is a trademark of Meta.
