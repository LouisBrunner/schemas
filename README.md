# schemas

JSON Schemas for config file formats that don't have one published anywhere.

Each schema lives at `schemas/<vendor>/<filename>.schema.json` and is published as-is via GitHub Pages at:

```text
https://schemas.lbrunner.net/<vendor>/<filename>.schema.json
```

Point your file at it the usual way:

```jsonc
{
  "$schema": "https://schemas.lbrunner.net/docker/config.schema.json",
}
```

```yaml
# yaml-language-server: $schema=https://schemas.lbrunner.net/home-assistant/addon-config.schema.json
```

```toml
#:schema https://schemas.lbrunner.net/rustup/settings.schema.json
```

## What's in here

- `atproto/`: an OAuth client's `client-metadata.json`
- `atuin/`: Atuin's client `config.toml`
- `clippy/`: Rust Clippy's `clippy.toml`
- `colima/`: Colima's per-profile `colima.yaml`
- `home-assistant/`: add-on `config.yaml`, `repository.yaml`, add-on translation strings, blueprint YAML, core `configuration.yaml`, and integration `translations/<lang>.json`/`strings.json`
- `checkov/`: Checkov's `.checkov.yaml`
- `docker/`: the Docker CLI's `~/.docker/config.json`
- `firefox/`: Firefox enterprise `policies.json`
- `hadolint/`: hadolint's `.hadolint.yaml`
- `karabiner/`: Karabiner-Elements' `karabiner.json`
- `mockery/`: mockery's `.mockery.yml`
- `ollama/`: Ollama's `config.json` and `server.json`
- `restish/`: Restish's `restish.json` config
- `rustup/`: rustup's `settings.toml`
- `tangled/`: the Tangled knot server's `config.toml`
- `textlint/`: textlint's `.textlintrc`
- `typst/`: Typst's `typst.toml` package manifest, including the tytanic `[tool.tytanic]` section

## Caveats

Most of these are reverse-engineered from official docs or, where available, the tool's own source (see the `description` in each schema for where it came from).
None of them come from an authoritative published schema, because one doesn't exist, so treat them as best-effort rather than exhaustive.

Issues and PRs to fill gaps are welcome.
