# Development

## Setup

```bash
npm ci                      # install dependencies
npm run compile             # build to dist/
npm run watch               # incremental build (tsc -watch)
```

## Testing

```bash
npm run lint                # eslint src/chat/*.ts
npm run test:pipeline       # fast pipeline tests (no VS Code, no LLM)
npm run test:agent-notify   # unit tests for subagent notifications
npm run test:undo           # E2E undo verification (requires jj)
npm run test:token          # token cost linearity test (real API call)
npm run test                # full suite (launches VS Code)
npm run cold-start         # verify worker boots
```

## Project Structure

```
src/
  extension.ts       # VS Code entry point
  chat/              # sidebar panel, webview, agent, session
  papers/            # paper downloader (9+ sources)
  bos/               # BOS framework
    worker.ts         # agent process (JSON-over-stdio)
    slash-commands/   # /init, /search, /contradiction, etc.
    domain/           # pure logic: contradiction, s-curve, etc.
    application/      # use-cases
    infrastructure/   # AI, config, persistence, subagent
  test/suite/        # Mocha + @vscode/test-electron
```

## Adding a Slash Command

1. Create `src/bos/slash-commands/<name>.ts`
2. Export from `src/bos/slash-commands/index.ts`
3. Register in `src/bos/worker.ts` via `slashRegistry.register(cmd, aliases?)`
4. Add to `staticSlashCommands` in `src/chat/panel.ts`
5. Add to hardcoded fallback list in `src/chat/webview/chat.js`

## Building

```bash
npm run compile   # TypeScript → dist/ (also copies webview assets)
```

The compile script runs `tsc -p ./` then copies `src/chat/webview/` to `dist/chat/webview/`.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make changes with tests
4. Ensure `npm run compile` and `npm run lint` pass
5. Submit a pull request

## License

MIT © Open1s