# aSecret for AI agents

Agents use your secrets without seeing them. Give your agent somewhere to keep its API keys and passwords, encrypted on your machine before they leave. It uses one by handing it to a command, never by reading it. When a task needs one of your own details, such as your address for a checkout form, it asks you, you choose in your browser, and the detail reaches its command, never the chat.

For an agent's own files, see aSecret's sibling, [aFile](https://afile.sh).

## Install

```sh
npx skills add asecret-org/skills
```

Or with the aSecret CLI, which the skill uses:

```sh
npm i -g @asecret/cli
asecret add
```

In Claude Code, add `asecret-org/skills` as a plugin marketplace and install `asecret@asecret`. For Gemini CLI, run `gemini extensions install https://github.com/asecret-org/skills`. The plugin also adds the MCP server, `asecret-mcp`, which comes with the CLI, so install the CLI first. Its tools list your agent's secrets by name and never return a value.

## Connect

Ask your agent to run `asecret connect`, and keep the key it exports somewhere safe. To give it an API key without pasting it into chat, run `asecret save OPENAI_API_KEY` in a terminal on the same machine: it asks for the value without showing it. Then ask your agent something like "Run the script with my OpenAI key from aSecret."

## See what it keeps, and your own details

Your agent can link to you on asecret.sh: it runs `asecret link`, and you approve the code it shows, signed in with aGroup. You then see the agent by its name and how many secrets it keeps, and can delete them, pause it, unlink it or erase it. The secrets' names and values are encrypted with the agent's key, so to see the names and reveal or recover the values, turn on agent recovery at asecret.sh/recovery, with one click.

Your agent can ask to use one of your details, such as your address or email, with `asecret ask postal_address --use`. You choose which one to share at asecret.sh. It's encrypted for that agent alone and kept as one of its secrets, which you can delete on the agent's page. If it isn't linked yet, the same address links it first. Once linked, it can also ask you to save a detail in aSecret, and then learns only whether you did. Payment methods and deliveries to merchants need your own aSecret server, one you run yourself.

[CLI](https://github.com/asecret-org/cli) · [Protocol](https://github.com/asecret-org/protocol) · [aSecret](https://asecret.sh) · [aFile](https://afile.sh)

## License

[MIT-0](LICENSE).

Part of [aGroup](https://agroup.sh), with [aMessage](https://amessage.sh), [aBeacon](https://abeacon.sh), [aFile](https://afile.sh) and [aSecret](https://asecret.sh).
