# Fork frontend integration

The frontend assets are built from
[`MarSeventh/Sanyue-ImgHub`](https://github.com/MarSeventh/Sanyue-ImgHub)
at commit `57328ee33897f31b43d7b79f057bb8d6daf7fb86`, matching the upstream
v2.7.9 frontend and the subsequent loading screen and file-manager updates.

Apply [sightengine.patch](sightengine.patch) to that source checkout before
building. It preserves the fork's Sightengine option, API user, API secret
and model settings, including the Chinese and English labels. The backend's
NSFWJS quota fallback and HuggingFace direct moderation remain in this repository.

Use Node.js 22 and the frontend lockfile:

```sh
git clone https://github.com/MarSeventh/Sanyue-ImgHub.git frontend-source
cd frontend-source
git checkout 57328ee33897f31b43d7b79f057bb8d6daf7fb86
git apply /absolute/path/to/CloudFlare-ImgBed/deploy/frontend/sightengine.patch
npm ci
npm test
npm run build
```

Replace this repository's `frontend-dist/` with the complete generated `dist/`
directory, including hashed assets, source maps and compressed files. Do not mix
different builds. Keep the patch when updating the frontend source revision and
check the security settings page after rebuilding.

The main repository is synchronized with upstream `main` at
`32f01da40abfd56de7bc605a796dfc24a9d30306`.
All upstream features and documentation are included; the fork's moderation
behavior and GHCR image publishing configuration are retained. AI tagging stays
disabled by default and requires a configured vision model and `AI_CONFIG_SECRET`
of at least 32 characters when enabled.
