# Pi Workspace

Pi Workspace coordinates the Pi CLI and Pi Roam projects below and runs on
[Workspace Kit](https://github.com/andornaut/workspace-kit) and
[Coordination Kit](https://github.com/andornaut/coordination-kit).

| You want                                                         | Install                                |
| ---------------------------------------------------------------- | -------------------------------------- |
| One project whose agents track work, messages and decisions      | Coordination Kit                       |
| Several projects run together, with their agent sessions in tmux | **Coordination Kit and Workspace Kit** |
| Scheduled, checked delivery as well                              | add Delivery Kit to either             |

## Projects

| Project                                                                                 | Description                                                                                                                           |
| --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| [pi-roam-context-autocompact](https://github.com/andornaut/pi-roam-context-autocompact) | Pi Roam plugin that compacts long conversations in the background, with limits scaled to each model's context window.                 |
| [pi-roam-llama-cpp](https://github.com/andornaut/pi-roam-llama-cpp)                     | Pi Roam plugin that offers the live models of a llama.cpp router.                                                                     |
| [pi-roam-model-filter](https://github.com/andornaut/pi-roam-model-filter)               | Pi Roam plugin that shortens the model picker with latest-version, exclusion and allowlist rules for each provider.                   |
| [pi-roam-pi-sync](https://github.com/andornaut/pi-roam-pi-sync)                         | Pi Roam plugin that mirrors model, filter, compaction and MCP server settings into the pi CLI.                                        |
| [pi-roam-plugin-settings](https://github.com/andornaut/pi-roam-plugin-settings)         | Pi Roam plugin that shows the settings of every plugin in one app.                                                                    |
| [pi-roam-vibe-acp](https://github.com/andornaut/pi-roam-vibe-acp)                       | Pi Roam plugin that adds Mistral Vibe's models over the Agent Client Protocol, with Pi Roam's own tools and approvals.                |
| [pi-roam-whisper-dictation](https://github.com/andornaut/pi-roam-whisper-dictation)     | Pi Roam plugin that adds dictation to the composer through a Wyoming Faster Whisper server.                                           |
| [pi-subagents](https://github.com/andornaut/pi-subagents)                               | Pi extension that runs subagents in-process, with trusted project resources and bounded execution. Fork of @gotgenes/pi-subagents.    |
| [pi-vibe-acp](https://github.com/andornaut/pi-vibe-acp)                                 | Pi extension that adds Mistral Vibe's models and a delegation tool over the Agent Client Protocol. Fork of @juanbenjumea/pi-vibe-acp. |

## Plugin runtime requirement

Plugins distributed through [pi.dev](https://pi.dev) must run on stock Pi or stock Pi Roam using only public APIs. They must not require changes to Pi or Pi Roam core or a core fork.

## Get started

Clone the projects beside this repository and use the Node version in `.nvmrc`.

```sh
npm ci --ignore-scripts && npm run prepare   # install, then set up the git hook
npm start -- --harness pi-roam               # create missing Pi Roam sessions
npm start                                    # later: resume them
npm stop                                     # stop all sessions and pause workspace wakes
npm run check                                # verify the configuration
make check                                   # lint Markdown, formatting and shell scripts in containers
npm run format                               # write Prettier formatting
npm run lint                                 # check Prettier formatting
```

Workspace Kit's
[getting started](https://github.com/andornaut/workspace-kit/blob/main/docs/guides/getting-started.md)
and [operations](https://github.com/andornaut/workspace-kit/blob/main/docs/guides/operations.md)
cover sessions.
