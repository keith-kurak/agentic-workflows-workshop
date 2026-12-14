# Workshop Todo

Read the versioned docs at https://docs.expo.dev/versions/v58.0.0/ before writing Expo code.

- The app is three Expo Router screens under `src/app/` (`index.tsx` Tasks, `done.tsx`, `admin.tsx`) on native tabs from `@expo/ui`. State lives in `src/state/todos.ts`; launch data and demo presets in `src/state/seed.ts`.
- Before you finish a change, run `npm run typecheck` and `npm run lint`.
- Use the Expo MCP server (`.mcp.json`) for builds, workflows and Expo Simulators.
- EAS workflows go in `.eas/workflows/`. Validate each file with `npx eas-cli workflow:validate <file>`.
