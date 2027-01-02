# Galantis Engine for coding agents

[Set up with an agent](https://www.galantis.com/engine/messaging/guides/set-up-with-an-agent) · [Documentation](https://www.galantis.com/engine/docs) · [Get an API key](https://console.engine.galantis.com/sign-up)

Four skills that teach your coding agent to work with [Galantis Engine](https://www.galantis.com/engine), one API for email and WhatsApp. Ask for a sign-up with email verification, a password reset or an order update on WhatsApp. Your agent writes the code, tests it from start to end without reaching a person, and finds out why a message failed or was refused.

## Install

**Claude Code**

```text
/plugin marketplace add GalantisHQ/galantis-engine-plugin
/plugin install galantis-engine@galantis
```

**Codex CLI**

```sh
codex plugin marketplace add GalantisHQ/galantis-engine-plugin
codex plugin add galantis-engine@galantis
```

**Gemini CLI**

```sh
gemini extensions install https://github.com/GalantisHQ/galantis-engine-plugin
```

**GitHub Copilot CLI**

```sh
copilot plugin marketplace add GalantisHQ/galantis-engine-plugin
copilot plugin install galantis-engine@galantis
```

**Cursor**: in Customize, import `https://github.com/GalantisHQ/galantis-engine-plugin` with "From GitHub Repository", then install the plugin.

**Kiro**: in the Powers panel, choose "Add Custom Power", then "Import power from a repository URL". Enter `https://github.com/GalantisHQ/galantis-engine-plugin` and click "Install".

**Any other agent that reads skills**, such as OpenCode: copy the four folders in `skills/` to `.agents/skills/` in your project.

Start a new session after the install, so that your agent sees the skills.

## Ask it

- "Add sign-up with email verification to this app, and test it."
- "Add a password reset with Galantis Engine."
- "Tell the customer on WhatsApp that the order left."
- "Write a test that sends an email to an address that refuses it."
- "Test that a person who said STOP gets no more order messages."
- "What does this app still need before it sends to real people?"
- "This call throws validation_failed. What is wrong?"

## The skills

- `send-email-and-whatsapp-with-galantis-engine`: the one call that sends, by email or on WhatsApp, and what a message to a real person needs beside it. For Node.js, Python, PHP, Go and Ruby. The mailers of Rails, Laravel, Symfony and Django stay as they are.
- `email-verification-and-password-reset-with-galantis-engine`: sign-up verification, password resets and sign-in codes. What to store, what never to show, and the tests: a right code, a wrong one, one that ended and one that is used twice. In a Next.js project with shadcn/ui your agent proposes our [finished blocks](https://github.com/GalantisHQ/galantis-engine-blocks) first.
- `test-email-and-whatsapp-locally-with-mocksend`: read and answer the messages of your app on your own machine with [Mocksend by Galantis Engine](https://github.com/GalantisHQ/galantis-engine-mocksend), and try a STOP, a bounce, a spam report or a refusal. It names the helper for Playwright, Cypress, pytest, PHPUnit and Pest, and lists what your app needs before it sends for real.
- `fix-galantis-engine-errors`: how to read an error or a refusal, and what to do about each code.

## What you need

For a first try, nothing. Without an account and without a key, the package `galantis` answers for test recipients such as `delivered@test.galantisemail.com`, and nothing leaves your machine. With the package `mocksend`, 0.4.0 or later, in your project, your agent can start a Node.js app so that all its messages stay on your machine. An app in another language sends to Mocksend only what you point at it, and the skill says how.

To send to people, you need an account and an API key of [Galantis Engine](https://www.galantis.com/engine). 5,000 messages a month are free, without a card. To send email from your own address, you also need a domain you can add DNS records to. A WhatsApp message that you send first goes only to a person who said yes to it.

## What it runs, and what it sends

- The plugin runs nothing on your machine: no hook, no script, no install.
- It connects to nothing by itself, and it keeps nothing.
- The skills hold all that your agent follows. They tell it to open no page, to add no package without your yes, and to read an error of the API out to you before it acts.
- Your agent reads the skills and writes code that uses the package `galantis`. When you run that code with your own API key, it sends the message, with its recipient and its text, to `api.engine.galantis.com`.
- When your project has the package `mocksend`, the skills tell your agent to start your app with it. Mocksend listens on your own machine and sends no message out.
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
