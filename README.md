<p align="center">
  <img src="https://raw.githubusercontent.com/aurekai/aurekai/main/assets/aurekai-logo.svg" alt="Aurekai" width="520" />
</p>

# setup-aurekai

GitHub Action to install the Aurekai CLI for CI workflows.

## Usage

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: aurekai/setup-aurekai@v0.8.0-alpha.1
  - run: akai doctor --deep
```