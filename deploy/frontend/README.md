# Fork frontend integration

The frontend assets are built from
[`MarSeventh/Sanyue-ImgHub`](https://github.com/MarSeventh/Sanyue-ImgHub)
at tag `v2.7.10` (commit `5e7b5c6f5b1e710801f1ebdfaaf642b06803831b`),
matching the upstream v2.7.10 frontend.

Apply [sightengine.patch](sightengine.patch) to that source checkout before
building. It preserves the fork's Sightengine option, API user, API secret
and model settings, including the Chinese and English labels. The backend's
NSFWJS quota fallback and HuggingFace direct moderation remain in this repository.

Use Node.js 22 and the frontend lockfile:

```sh
git clone https://github.com/MarSeventh/Sanyue-ImgHub.git frontend-source
cd frontend-source
git checkout v2.7.10
git apply /absolute/path/to/CloudFlare-ImgBed/deploy/frontend/sightengine.patch
npm ci
npm test
npm run build
```

The Docker image build does this automatically: the `frontend` stage in the
`Dockerfile` clones the Sanyue-ImgHub tag matching `APP_VERSION`, applies
`sightengine.patch`, and builds `dist/` into the image. The committed
`frontend-dist/` may therefore lag behind; it is only a fallback for
non-Docker deployments. Keep the patch when updating the frontend source
revision and check the security settings page after rebuilding.

The main repository backend and the frontend assets above are both
synchronized with upstream release `v2.7.10`
(`304ceedaec9d5416f1c827f622d17f77262b14fa`).
All upstream features and documentation are included; the fork's moderation
behavior and GHCR image publishing configuration are retained. AI tagging stays
disabled by default and requires a configured vision model and `AI_CONFIG_SECRET`
of at least 32 characters when enabled.
