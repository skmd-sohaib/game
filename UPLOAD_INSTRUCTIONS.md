# Upload instructions

1. Download and extract `after-zero-community-kit.zip`.
2. Open the extracted `after-zero-community-kit` folder.
3. Copy all files and folders inside it into the root of your existing AFTER ZERO repository.
4. Replace the two placeholder URLs in `README.md` with your actual live game and GitHub repository URLs.
5. Review `LICENSE` and `ASSET_LICENSE.md` before publishing. The included MIT license is intended for original source code and documentation, not third-party media assets.
6. Commit and push the new files.
7. In GitHub repository Settings → General → Features, enable Discussions if you want community discussions.
8. Check repository Settings → Branches and configure a main-branch protection rule requiring pull requests. Choose required checks only after confirming the workflow matches your repository.
9. Verify the GitHub Actions workflow. It assumes an npm lockfile and `npm ci`; if your project uses pnpm or yarn, update the workflow and cache configuration first.
10. Confirm Vercel preview and production deployment settings before accepting outside pull requests.
