# Agentic workflows workshop: starter app

A small Expo todo app for the one-hour agentic workflows workshop. In the workshop, you ask your coding agent to add four workflows to your fork:

1. Local development with an Expo Simulator.
2. An e2e test on each pull request commit, recorded once and replayed in CI with no model calls.
3. Agent verification of a pull request on two iPhones, with the evidence in a PR comment.
4. Issue to PR: comment `/agent` on an issue, and an agent opens a verified PR.

This repo has none of the workflows. You add them during the workshop.

## Before the workshop

1. Fork this repo, then clone your fork.
2. Install the dependencies: `npm install`.
3. In `app.json`, change `ios.bundleIdentifier` and `android.package` from `com.example.workshoptodo` to an ID of your own.
4. Link the project to your Expo account: `npx eas-cli@latest init`.
5. Do the setup steps on the workshop page.

## Run the app

```sh
npm start
```

The app needs a development build. See [Create a development build](https://docs.expo.dev/develop/development-builds/create-a-build/).

## Credits

Based on [jacobhammerle/todo-app](https://github.com/jacobhammerle/todo-app) by Jacob Hammerle, under the MIT License. See [LICENSE](LICENSE).
