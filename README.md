# Spawnite plugin

This repository is the plugin marketplace for [Spawnite](https://wiki.spawnite.com), the multiplayer game engine and platform built for your agent. Add it to Claude Code once, and your agent can create a game, run it, look at it and read the Spawnite docs on its own.

The marketplace holds two plugins:

- **`spawnite`**, Spawnite Studio: the Spawnite MCP server, the skills that build a game, its models and its sprites, the `/spawnite:new-game` command, and the hooks that hand your agent what you send from a game's devtools.
- **`blender-live`**, Spawnite Blender Live: runs Blender Lab's MCP server, so the model-builder skill can build a model in your open Blender while you watch.

Each release of the `@spawnite` packages writes this repository again. This copy is release 0.1.0-beta.114, and its MCP server is pinned to it: the plugin runs `@spawnite/mcp@0.1.0-beta.114` from npm, so its skills name the tools that server has.

## Install

Run the following commands once:

```sh
claude plugin marketplace add spawnite/plugin
claude plugin install spawnite@spawnite
```

Then start a new Claude Code session. Inside a session, `/plugin install spawnite --marketplace spawnite/plugin` does both in one command.

To watch a model take shape in Blender, also run `claude plugin install blender-live@spawnite`. [Blender](https://wiki.spawnite.com/learn/blender/#watch-a-model-being-built) says what it needs.

## Update

Claude Code doesn't update a plugin from this marketplace on its own. To receive each release, open `/plugin`, select **Marketplaces**, select `spawnite`, then select **Enable auto-update**. To update once instead, run `claude plugin update spawnite@spawnite`.

For Codex and other agents, and to check that the connection works, see [Connect your agent](https://wiki.spawnite.com/learn/connect-your-agent/). `npx @spawnite/cli plugin install` installs this plugin in Claude Code and connects the Spawnite MCP server to Codex, for whichever of the two is on your `PATH`.

## License

The plugins are under the MIT No Attribution License (MIT-0), as [LICENSE](LICENSE) says. The `@spawnite/mcp` server they run from npm is under the [Spawnite License 1.0](https://spawnite.com/license/1.0).
