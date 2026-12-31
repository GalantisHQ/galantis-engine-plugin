[![Galantis Engine for coding agents](https://raw.githubusercontent.com/GalantisHQ/galantis-engine-plugin/main/.github/cover.png)](https://www.galantis.com/engine)

# Galantis Engine for coding agents

[![License: MIT](https://img.shields.io/badge/license-MIT-143cff)](LICENSE)

[Set up with an agent](https://www.galantis.com/engine/messaging/guides/set-up-with-an-agent) · [Documentation](https://www.galantis.com/engine/docs) · [Get an API key](https://console.engine.galantis.com/sign-up)

Three skills that teach your coding agent to work with [Galantis Engine](https://www.galantis.com/engine), one API for email and WhatsApp. Your agent writes the code that sends, tests it without reaching a person, and finds out why a message failed or was refused.

They work in Claude Code, Codex, Cursor, Gemini CLI and any other agent that reads skills.

## Install

In Claude Code, add this repository as a marketplace, then install the plugin:

```text
/plugin marketplace add GalantisHQ/galantis-engine-plugin
/plugin install galantis-engine@galantis
```

In Gemini CLI, install this repository as an extension:

```sh
gemini extensions install https://github.com/GalantisHQ/galantis-engine-plugin
```

In Codex, Cursor and any other agent that reads skills:

```sh
npx skills add GalantisHQ/galantis-engine-plugin
```

## Ask it

- "Write the code that emails a customer when an order is packed."
- "Add a password reset email to this app with Galantis Engine."
- "Write a test that sends an email and gets a bounce."
- "This call throws validation_failed. What is wrong?"

## What you need

For a first try, nothing. Without an account and without a key, the package `galantis` answers for test recipients such as `delivered@test.galantisemail.com`, and nothing leaves your machine.

To send to people, you need an account and an API key of [Galantis Engine](https://www.galantis.com/engine). 5,000 messages a month are free, without a card. To send email from your own address, you also need a domain you can add DNS records to.

## The skills

- `galantis-engine-send`: the one call that sends, by email or on WhatsApp, and what a message to a real person needs beside it.
- `galantis-engine-sandbox`: recipients that stand for no person, so you can try a delivery, a bounce, a spam report and a refusal.
- `galantis-engine-errors`: how to read an error or a refusal, and what to do about each code.

## What it runs, and what it sends

- The plugin runs nothing on your machine: no hook, no script, no install.
- It connects to nothing by itself, and it keeps nothing.
- Your agent reads the skills and writes code that uses the package `galantis`. When you run that code with your own API key, it sends the message, with its recipient and its text, to `api.engine.galantis.com`.
- The skills tell your agent to leave your API key alone: never to print it, never to write it in code and never to open the file it stands in.

Our [privacy policy](https://www.galantis.com/engine/legal/privacy-policy) and [terms](https://www.galantis.com/engine/legal/terms-of-service) say the rest.

## When something goes wrong

- A message failed or was refused: paste the error or the answer, and ask what to do about it.
- Anything else: [www.galantis.com/engine/contact](https://www.galantis.com/engine/contact) or support@galantis.com.

## Documentation and help

- [Documentation](https://www.galantis.com/engine/docs) and [every error with its fix](https://www.galantis.com/engine/messaging/errors)
- For AI assistants and coding agents: [llms.txt](https://www.galantis.com/engine/llms.txt). Every page of the documentation is also there as Markdown: add `.md` to its address
- Questions: support@galantis.com, or [an issue on GitHub](https://github.com/GalantisHQ/galantis-engine-plugin/issues)

## License

[MIT](LICENSE). Galantis is a trade name of DigiFist BV, Antwerp, Belgium.
