# creft-action

[creft](https://github.com/chrisfentiman/creft) turns markdown files into executable CLI commands — write a skill once, run it anywhere. This action installs creft in your GitHub Actions workflow so the same skills your agents run locally work in CI.

```yaml
- uses: chrisfentiman/creft-action@v1
  with:
    run: creft deploy staging
```

Installed, cached, done.

## Examples

### Pin a version

```yaml
- uses: chrisfentiman/creft-action@v1
  with:
    version: '0.2.8'
    run: creft deploy staging
```

### Run multiple skills

```yaml
- uses: chrisfentiman/creft-action@v1
  with:
    run: |
      creft lint
      creft test
      creft deploy staging
```

### With plugins

```yaml
- uses: chrisfentiman/creft-action@v1
  with:
    plugins: |
      my-org/my-plugin
    run: creft deploy staging
```

### Install only

Skip `run` to use creft in subsequent steps:

```yaml
- uses: chrisfentiman/creft-action@v1

- name: List available skills
  run: creft list
```

## Inputs

| Input | Description | Default |
|---|---|---|
| `version` | creft version to install (e.g. `"0.2.8"`) | `latest` |
| `run` | Skill command(s) to execute. Newline-separated. | _(none)_ |
| `plugins` | Plugins to install before running. Newline-separated. | _(none)_ |
| `token` | GitHub token for release download. | `${{ github.token }}` |

## Outputs

| Output | Description |
|---|---|
| `version` | The creft version that was installed. |
| `cache-hit` | `true` if restored from cache, `false` if freshly downloaded. |

## Caching

The binary is cached across workflow runs using `actions/cache@v4`. Cache keys include version + OS + architecture, so nothing collides. On a cache hit, the download is skipped entirely.

## Platform support

| Runner | Supported |
|---|---|
| `ubuntu-latest` (x86_64) | Yes |
| `ubuntu-latest` (ARM64) | Yes |
| `macos-latest` (ARM64) | Yes |
| `macos-latest` (x86_64) | Yes |
| Windows | No |

## Get creft

Install locally to start building skills:

```sh
curl creft.run | sh
```

[Main repo](https://github.com/chrisfentiman/creft) | [Docs](https://github.com/chrisfentiman/creft/tree/main/docs) | [Skill Reference](https://github.com/chrisfentiman/creft/blob/main/docs/skill-reference.md)

## License

MIT
