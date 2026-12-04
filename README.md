# AxiGitHubActions

A reusable composite GitHub Action that configures the MSVC developer environment required by Axi's native Windows builds.

## Usage

```yaml
steps:
  - name: Configure MSVC for Axi
    uses: 0XOPx/AxiGitHubActions@main
```

## Inputs

| Input | Default | Description |
|---|---|---|
| `arch` | `x64` | MSVC target architecture |

The action lets Visual Studio select its installed default toolset. It does not force a toolset version, which keeps it compatible with runners whose installed Visual Studio toolset version differs.

## Requirements

- A Windows GitHub Actions runner with Visual Studio Build Tools installed, such as `windows-latest`.
- The action uses `ilammy/msvc-dev-cmd@v1` to configure the MSVC developer environment.
