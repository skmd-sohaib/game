# Contributing to AFTER ZERO

Thank you for considering a contribution. Contributions of code, art, audio, documentation, testing and thoughtful feedback are welcome.

## Before you start

1. Read the README and relevant documents in `docs/`.
2. Search existing issues and pull requests to avoid duplicate work.
3. For a large feature, new gameplay system, major visual change or new dependency, open an issue or discussion first and wait for maintainer feedback.
4. Never include assets unless you created them or have permission to redistribute them.

## Ways to contribute

- **Code:** gameplay, controls, physics, rendering, UI, PWA, accessibility and performance.
- **3D art:** characters, props, buildings, terrain and vegetation.
- **Animation:** locomotion, interaction and environmental animation.
- **Audio:** ambience, footsteps, UI sounds and radio effects.
- **Testing:** device compatibility, reproducible bugs and performance reports.
- **Documentation:** setup instructions, guides and corrections.
- **Feedback:** level design, usability and gameplay suggestions.

## Development workflow

1. Fork the repository.
2. Create a branch from the current default branch:
   - `feature/short-description`
   - `fix/short-description`
   - `docs/short-description`
   - `assets/short-description`
3. Make one focused change.
4. Follow the existing project architecture and formatting.
5. Run the available lint, type-check, test and build scripts. Check `package.json` for the actual script names.
6. Test the change in a browser. Test mobile controls when relevant.
7. Commit with a clear message, for example `fix: prevent camera clipping near walls`.
8. Open a pull request and complete the template.

Do not commit directly to the protected main branch. Do not force-push shared branches.

## Code expectations

- Use TypeScript types and follow the existing strictness settings.
- Keep rendering, gameplay logic, UI, physics and persistence separated.
- Avoid unnecessary dependencies and large bundles.
- Dispose of Three.js resources when they are no longer used.
- Avoid per-frame React state updates for high-frequency game-loop values.
- Handle loading failures and missing assets gracefully.
- Do not add dead buttons, fake functionality or unimplemented controls presented as complete.
- Keep keyboard and touch interactions usable.
- Do not introduce secrets, API keys, private credentials or personal data.

## Asset contribution rules

Before submitting a model, texture, animation, sound or image, provide:

- Asset name and intended use.
- Creator / source.
- Exact license and a link to it.
- Any attribution requirements.
- File format and approximate file size.
- Whether you created or modified the asset.

Preferred formats and optimization guidance are in `docs/ASSET_GUIDELINES.md`.

Do not submit ripped game assets, unlicensed music, copyrighted characters, watermarked files or assets whose license is unclear. A link to an asset is not permission to redistribute it.

## Pull request expectations

A pull request should:

- Explain what changed and why.
- Link the related issue, if one exists.
- Include screenshots or a short recording for visual changes when possible.
- Explain how the change was tested.
- Mention performance or compatibility impact.
- Identify new assets and include their license information.

The maintainer may request changes, decline a contribution or ask for a smaller scope. Opening a pull request does not guarantee acceptance or inclusion in a release.

## Review and deployment

All contributions are subject to maintainer review. Only approved changes should be merged into the default branch. Vercel preview deployments may be used to review pull requests; production deployment should follow the repository's configured branch and deployment settings.

## Questions

Open a GitHub Discussion if Discussions are enabled, or create an issue using the Question template.

Thank you for helping build AFTER ZERO.
