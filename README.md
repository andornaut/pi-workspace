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

| Project                                                                                 | Description                                                        |
| --------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| [pi-roam-context-autocompact](https://github.com/andornaut/pi-roam-context-autocompact) | Catalog-aware, advisory context compaction                         |
| [pi-roam-plugin-settings](https://github.com/andornaut/pi-roam-plugin-settings)         | Central plugin settings app for Pi Roam plugins                    |
| [pi-roam-llama-cpp](https://github.com/andornaut/pi-roam-llama-cpp)                     | Live llama.cpp router models for Pi Roam                           |
| [pi-roam-model-filter](https://github.com/andornaut/pi-roam-model-filter)               | Provider-scoped ModelPicker filters                                |
| [pi-roam-pi-sync](https://github.com/andornaut/pi-roam-pi-sync)                         | Syncs Pi Roam's model, filter, compaction and MCP settings to `pi` |
| [pi-roam-vibe-acp](https://github.com/andornaut/pi-roam-vibe-acp)                       | Mistral Vibe models over ACP                                       |
| [pi-roam-whisper-dictation](https://github.com/andornaut/pi-roam-whisper-dictation)     | Dictation using a Wyoming Faster Whisper server                    |
| [pi-subagents](https://github.com/andornaut/pi-subagents)                               | Hardened in-process subagents for the Pi CLI                       |
| [pi-vibe-acp](https://github.com/andornaut/pi-vibe-acp)                                 | Mistral Vibe provider for the Pi CLI, shared with pi-roam-vibe-acp |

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
