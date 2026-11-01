# Unraid templates

Unraid Community Apps templates for:

- [Model Workshop Manager](https://github.com/Lucifix/model-workshop-manager), a
  self-hosted tracker for model kits, paints and builds.
- [NewsNest](https://github.com/Lucifix/newsnest), a self-hosted news feed that
  learns what you care about.

```text
ca_profile.xml                       repository profile shown in Community Apps
templates/model-workshop-manager.xml the Model Workshop Manager template
templates/newsnest.xml               the NewsNest template
```

## Model Workshop Manager

- **Image:** `lucifix/model-workshop-manager:latest` from Docker Hub.
- **Port:** host 8080 → container 3000.
- **Folders:** data and backups are separate folders under
  `/mnt/user/appdata/model-workshop-manager/`.
- **User:** runs as `99:100` (`--user 99:100` under _Extra Parameters_).
  Unraid creates missing appdata folders owned by `nobody:users`, so the
  image's default uid 1000 couldn't write there.

Support and bug reports go to the main project's
[Discussions](https://github.com/Lucifix/model-workshop-manager/discussions)
and [issues](https://github.com/Lucifix/model-workshop-manager/issues).

## NewsNest

- **Image:** `lucifix/newsnest:latest` from Docker Hub (amd64 and arm64).
- **Port:** host 3095 → container 8080.
- **Folders:** config and data are separate folders under
  `/mnt/user/appdata/newsnest/`. The config folder is filled from the example
  config on first start.
- **Variables:** `NEWSNEST_PASSWORD` is required (no password, no access).
  `ANTHROPIC_API_KEY` is optional; without it stories are shown newest first.
  Unraid passes `TZ` on its own.
- **User:** runs as `99:100`, for the same reason as above.

Bug reports go to the main project's
[issues](https://github.com/Lucifix/newsnest/issues).
