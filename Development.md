If you only want to write a practice tool, start with the [Practice SDK example](https://github.com/bgoonz/MusicLab/wiki/Practice-SDK). To work on the player, library or SDK itself, run the project locally.

## Run the app

Use the Node.js version in [`.nvmrc`](https://github.com/bgoonz/MusicLab/blob/main/.nvmrc) and install pnpm. From a terminal, run the following commands.

```sh
git clone https://github.com/bgoonz/MusicLab.git
cd MusicLab
pnpm install
pnpm run dev
```

Open [localhost:5173](http://localhost:5173). Try the [local Timing Trainer](http://localhost:5173/practice/metronome-with-silent-bars) as a guest. Start and stop the click, change the tempo and reload the page. You can try built-in tools without configuring hosted AI or account sync.

Keep the app on `localhost:5173` and the sandbox on `127.0.0.1:5174`. The separate hosts isolate tool code. The app proxies `/api` to the local server on `127.0.0.1:8787`. See the [setup guide](https://github.com/bgoonz/MusicLab/blob/main/docs/setup.md) for optional services.

## Trace a tool from the library to the player

| Question | Where to look |
| --- | --- |
| Which URL opens a tool? | [Practice routes](https://github.com/bgoonz/MusicLab/blob/main/apps/web/src/library/practice-routes.ts) maps the public slug to a template filename. |
| What does a musician actually run? | [Timing Trainer](https://github.com/bgoonz/MusicLab/blob/main/templates/gap-click-ramp.html) is a complete tool with its manifest, controls and scoring logic. |
| How is a file accepted? | [Tool file parser](https://github.com/bgoonz/MusicLab/blob/main/packages/protocol/src/tool-file.ts) reads the manifest and validates it against the shared schema. |
| How does it reach the player? | [Sandbox and protocol](https://github.com/bgoonz/MusicLab/blob/main/docs/code-architecture/04-sandbox-and-protocol.md) follows messages between the app and the isolated frame. |
| Where does progress go? | [Data model](https://github.com/bgoonz/MusicLab/blob/main/docs/code-architecture/07-data-model.md) covers guest storage, signed-in accounts and imports. |
| How does the Workshop build a tool? | [AI generation](https://github.com/bgoonz/MusicLab/blob/main/docs/code-architecture/08-ai-generation.md) covers prompts, generation, validation and repair. |

## Check a change

Read the [working rules](https://github.com/bgoonz/MusicLab/blob/main/docs/rules.md) before editing a shared checkout. Run `npm run status` from the project root to check ongoing work.

- `npm run checks` runs type checking, lint, unit tests and Worker tests.
- `npm run e2e:changed -- --list` shows which browser tests the change is likely to affect.
- `npm run e2e:changed` runs the selected tests. Shared SDK or protocol changes can require the full suite. See the [testing guide](https://github.com/bgoonz/MusicLab/blob/main/docs/code-architecture/10-testing.md).

[Repository map](https://github.com/bgoonz/MusicLab/blob/main/docs/code-architecture/02-repository-map.md) · [Template examples](https://github.com/bgoonz/MusicLab/blob/main/templates/README.md) · [Documentation index](https://github.com/bgoonz/MusicLab/blob/main/docs/README.md)
