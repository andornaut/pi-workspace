# Pi Workspace

Pi Workspace coordinates the Pi Roam plugin projects with Coordination Kit and
Workspace Kit.

## Projects

| Plugin | Description |
| --- | --- |
| [pi-roam-context-autocompact](https://github.com/andornaut/pi-roam-context-autocompact) | Catalog-aware, advisory context compaction |
| [pi-roam-llama-cpp](https://github.com/andornaut/pi-roam-llama-cpp) | Live llama.cpp router models for Pi Roam |
| [pi-roam-model-filter](https://github.com/andornaut/pi-roam-model-filter) | Provider-scoped ModelPicker filters for stock Pi Roam 1.11.0 |
| [pi-roam-whisper-dictation](https://github.com/andornaut/pi-roam-whisper-dictation) | Dictation using a Wyoming Faster Whisper server |

## Get started

Clone the projects beside this repository and install the Node version in `.nvmrc`,
then run `npm ci --ignore-scripts` and `npm start -- --harness pi-roam`. Later,
`npm start` resumes the existing sessions, `npm stop` stops them and
`npm run check` verifies the configuration.

See Workspace Kit's
[getting started](https://github.com/andornaut/workspace-kit/blob/main/docs/guides/getting-started.md)
and [operations](https://github.com/andornaut/workspace-kit/blob/main/docs/guides/operations.md).
