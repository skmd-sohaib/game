# Development Setup

## Requirements

- Git
- Node.js version compatible with the repository's Vite version
- npm, pnpm or yarn matching the existing lockfile
- A modern browser with WebGL support
- VS Code or another editor

## Setup

1. Clone or fork the repository.
2. Open the project folder in your editor.
3. Check `package.json`, the lockfile and README for the package manager and supported Node version.
4. Install dependencies using the matching package manager:
   - npm: `npm install`
   - pnpm: `pnpm install`
   - yarn: `yarn install`
5. Copy any documented example environment file if one exists. Never commit real secrets.
6. Run the development script defined in `package.json`, commonly `npm run dev`.
7. Open the local URL printed by Vite.

## Before opening a pull request

Inspect `package.json` and run the scripts that actually exist. Common examples are:

- `npm run lint`
- `npm run typecheck`
- `npm test`
- `npm run build`

Do not assume every script is configured. Report clearly which checks were run and which were unavailable.

## Testing

Test the following where relevant:

- Desktop keyboard and mouse controls.
- Mobile touch controls.
- Camera collision and character grounding.
- Item pickup and inventory state.
- Mission progression.
- Save and resume.
- PWA installation.
- Offline behaviour after required assets have been cached.
- Browser console and network errors.

## Troubleshooting

- If the 3D scene is blank, check WebGL support, browser console errors and failed asset requests.
- If models are missing, verify file paths and filename casing.
- If performance is poor, reduce quality settings and inspect texture sizes, draw calls, shadows and vegetation density.
- If offline mode fails, inspect service-worker registration and cache contents.
