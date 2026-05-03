# setup-aurekai

GitHub Action to install the Aurekai CLI for CI workflows.

## Usage

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: aurekai/setup-aurekai@v0.8.0-alpha.1
  - run: akai doctor --deep
```