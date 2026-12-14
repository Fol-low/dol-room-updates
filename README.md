# dol-room-updates

This public repository contains update metadata and announcement/image references only for the DoL Custom Room mod. It does **not** host the mod source code or installation packages.

## Feeds

The mod reads these files from the `main` branch:

- `latest.json` — current-version status, release notes, optional image URLs, and an optional HTTPS download URL hosted elsewhere.
- `announce.json` — announcement text, optional HTTP(S) image URLs, and an optional HTTP(S) button URL.

Remote fields are rendered as plain text or validated HTTP(S) links; remote HTML and scripts are never executed.

Both feeds are enabled for the v0.1 test release. `downloadUrl` points to the maintainer-provided Xunlei pan page, not to this metadata repository. The package itself is still not hosted here.

`latest.json` also carries `legacyVersionPrefixes` (`["0.15."]`): installations of the older 0.15.x line are treated as out of date once, so they still receive the v0.1 notice even though 0.1 sorts numerically lower.

### Activate an update

After the separate package location is confirmed, set `latest.json` to an object like:

```json
{
  "schema": 1,
  "enabled": true,
  "version": "0.15.8",
  "title": "发现新版本",
  "notes": "更新说明",
  "images": [],
  "downloadUrl": "https://<the-separate-mod-host>/<package>"
}
```

Do not upload the package or source here. `downloadUrl` should be the user-provided external distribution address.

### Publish an announcement

Set `announce.json` to an object like:

```json
{
  "schema": 1,
  "enabled": true,
  "id": "announcement-id",
  "title": "公告标题",
  "body": "公告正文",
  "images": ["https://<image-host>/<image>.png"],
  "button": { "label": "了解更多", "url": "https://<destination>" }
}
```

Set `enabled` to `false` to suppress the feed and clear the local announcement cache. Keep linked images externally hosted; do not upload packages, source, or unrelated data to this repository.
