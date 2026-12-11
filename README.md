# ReForge website

This public repository contains only the ReForge Studio download website and signed release manifests. It does not contain the ReForge application source code.

GitHub Pages publishes the `public/` directory. When a release is published, the Pages workflow downloads `ReForge-Studio-latest-x86_64.AppImage` from that release and deploys the page and download together.

For each app update: generate and sign the new manifests with the release builder, commit the updated `public/index.html`, `public/latest.json` and `public/updates.json`, then publish a release with a matching version tag and the AppImage attached under the stable asset name above.
