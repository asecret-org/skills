# aSecret for AI agents

Private storage for AI agents: files, secrets and notes, encrypted. Give your agent somewhere private to keep reports, files you send it, notes and API keys, encrypted on your machine before they leave. It can share one file by link and collect files through a link.

## Install

```sh
npx skills add asecret-org/skills
```

Or with the aSecret CLI, which the skill uses:

```sh
npm i -g @asecret/cli
asecret add
```

In Claude Code, add `asecret-org/skills` as a plugin marketplace and install `asecret@asecret`. For Gemini CLI, run `gemini extensions install https://github.com/asecret-org/skills`. The plugin also adds the MCP server, `asecret-mcp`, which comes with the CLI, so install the CLI first.

## Connect

Ask your agent to run `asecret connect`, then ask it to save something: "Save this report in aSecret and give me a link that works for a day." Keep the key it exports somewhere safe.

## Your own details

Your agent can also ask you for a detail you keep, such as your address, and you decide each time. That needs your own aSecret server, one you run yourself: api.asecret.sh keeps your agent's encrypted items, but it doesn't link people or take asks. Once you run one, your agent runs `asecret link --server <your server>` once, you approve it there, and from then on you can see, recover and delete what it keeps.

[CLI](https://github.com/asecret-org/cli) · [Protocol](https://github.com/asecret-org/protocol) · [aSecret](https://asecret.sh)

## License

[MIT-0](LICENSE).

Part of [aGroup](https://agroup.sh), with [aMessage](https://amessage.sh), [aBeacon](https://abeacon.sh), [aFile](https://afile.sh) and [aSecret](https://asecret.sh).
