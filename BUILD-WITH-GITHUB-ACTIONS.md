# Build LIQUOR automatically on GitHub

This source tree includes `.github/workflows/windows-release.yml`. GitHub Actions uses a hosted Windows machine to compile the x64 runtime and Tauri launcher, compile the replacement shaders, and package the portable ZIP, Windows installer, and SHA-256 checksums.

## Important: keep the website repository separate

`LiquorDev/LIQUOR` is your GitHub Pages website. Do **not** upload this desktop application's source over that repository, because it would mix the app source with the website. Create a separate public repository, for example `LiquorDev/LIQUOR-Desktop`.

## Add the source to GitHub

1. Create a new repository at <https://github.com/new>, named `LIQUOR-Desktop`.
2. Extract the complete source ZIP on your PC.
3. Upload the contents of the `liquor-source` folder to the new repository's `main` branch. Keep the `.github/workflows/windows-release.yml` path intact. The `.github` folder is important: it contains the build automation.
4. Commit the upload. A push to `main` automatically starts the Windows build.

If GitHub's browser uploader makes it difficult to include the hidden `.github` folder, create a new file in GitHub named `.github/workflows/windows-release.yml` and paste in the workflow from this source archive before committing the rest of the source.

## Download the build

1. Open the new repository and select **Actions**.
2. Open the **Windows release** workflow run.
3. Wait for the run to finish with a green check mark.
4. Scroll to **Artifacts** and download **LIQUOR-Windows-x64**.
5. Extract the downloaded artifact ZIP. It contains:
   - `liquor-win64.zip` — portable LIQUOR build
   - `LIQUOR-Setup.exe` — Windows installer
   - `SHA256SUMS.txt` — checksums for the release files

You can also rerun the workflow from **Actions → Windows release → Run workflow**.

The first build may take a while. Build failures are shown in the workflow log; no executable is produced unless all packaging checks pass.
