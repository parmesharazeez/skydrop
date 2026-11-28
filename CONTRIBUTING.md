# Contributing to SKYDROP

SKYDROP is a procedural browser game built with React, React Three Fiber, Three.js, and Vite. Keep changes focused and describe the player-visible behavior they improve.

## Local setup

Use Node.js 22.12 or newer and npm. Fork the repository if you do not have write access, then clone your fork. From the repository root:

```sh
npm ci
git switch -c your-change-name
npm run dev
```

Open the URL printed by Vite. See [README.md](README.md) for controls, troubleshooting, and the source layout.

## Project constraints

- Keep the game usable without a backend or paid APIs.
- Build game geometry and audio locally; avoid introducing remote models, textures, fonts, or audio downloads.
- Keep mission rules in the shared simulation so the HUD and rendered world agree.
- When changing dependencies, commit both `package.json` and `package-lock.json`.
- Avoid committing `node_modules`, generated build output, credentials, or personal data.

## Check a change

Run the relevant automated checks from the repository root before opening a pull request:

```sh
npm test
npm run lint
npm run build
```

`npm test` runs the Node.js tests in `tests/*.test.js`. `npm run lint` runs ESLint followed by the Prettier check. If formatting fails, use `npm run format`, review the diff for unrelated edits, and rerun the checks.

Add a regression test for changes to pickup, delivery, scoring, collisions, mission progression, or persistence when the existing tests do not cover the behavior. Documentation-only changes usually need a Markdown preview and verification of any commands or links they introduce.

## Manual gameplay checks

For gameplay or interface changes, check the affected flows in the browser:

- Start a mission and verify keyboard movement, altitude control, and camera orbit.
- Pick up a package, brake over its assigned target, and release it. Check the resulting score and delivery state.
- Pause and resume with Escape; switch away from the tab and verify that active flight pauses.
- Check mission completion, timeout, and retry when changing mission state.
- Reload on the same origin and check saved progress when changing persistence.
- Check touch controls and small-screen layout when changing mobile UI. State the device or emulator used.
- Check mute, volume, and audible output when changing audio.

Report only the checks you actually performed. Include browser, device, and test conditions with performance measurements.

## Pull requests

Explain the problem, the resulting behavior, and how you verified it. Include screenshots or a short recording for visible changes, and note any checks you could not run. Keep unrelated cleanup in a separate change.

## Bug reports

Include the browser and operating system, mission name, reproduction steps, expected behavior, and actual behavior. Mention whether the issue occurs with keyboard or touch input and whether it persists after a reload. Include relevant console errors after removing sensitive information.
