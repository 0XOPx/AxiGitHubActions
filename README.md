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
| `toolset` | `latest` | Visual Studio toolset version |

## Requirements

- A Windows GitHub Actions runner with Visual Studio Build Tools installed, such as `windows-latest`.
- The action uses `ilammy/msvc-dev-cmd@v1` to configure the MSVC developer environment.
