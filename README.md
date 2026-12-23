# Pi Workspace

Pi Workspace coordinates the Pi Roam plugin projects below and runs on
[Workspace Kit](https://github.com/andornaut/workspace-kit) and
[Coordination Kit](https://github.com/andornaut/coordination-kit).
[Delivery Kit](https://github.com/andornaut/delivery-kit) is an optional add-on
for scheduled, checked delivery.

| You want                                                         | Install                                |
| ---------------------------------------------------------------- | -------------------------------------- |
| One project whose agents track work, messages and decisions      | Coordination Kit                       |
| Several projects run together, with their agent sessions in tmux | **Coordination Kit and Workspace Kit** |
| Scheduled, checked delivery as well                              | add Delivery Kit to either             |

## Projects

| Plugin                                                                                  | Description                                                  |
| --------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| [pi-roam-context-autocompact](https://github.com/andornaut/pi-roam-context-autocompact) | Catalog-aware, advisory context compaction                   |
| [pi-roam-llama-cpp](https://github.com/andornaut/pi-roam-llama-cpp)                     | Live llama.cpp router models for Pi Roam                     |
| [pi-roam-model-filter](https://github.com/andornaut/pi-roam-model-filter)               | Provider-scoped ModelPicker filters for stock Pi Roam 1.11.0 |
| [pi-roam-whisper-dictation](https://github.com/andornaut/pi-roam-whisper-dictation)     | Dictation using a Wyoming Faster Whisper server              |

## Get started

Clone the projects beside this repository and use the Node version in `.nvmrc`.

```sh
npm ci --ignore-scripts && npm run prepare   # install, then set up the git hook
npm start -- --harness pi-roam               # create each crew's session
npm start                                    # later: resume them
npm stop
npm run check                                # verify the configuration
```

Workspace Kit's
[getting started](https://github.com/andornaut/workspace-kit/blob/main/docs/guides/getting-started.md)
and [operations](https://github.com/andornaut/workspace-kit/blob/main/docs/guides/operations.md)
cover sessions.

## Delivery

No delivery apps are configured, so no Delivery Kit runner runs. The package
remains installed only because Workspace Kit 10.1.0 requires it, and will be
removed after a release that makes it optional is published and approved for
installation. Push to `main` with Git, then
[close the work item](https://github.com/andornaut/coordination-kit/blob/main/docs/guides/standalone.md).
