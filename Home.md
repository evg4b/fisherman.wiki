<!--suppress HtmlDeprecatedAttribute -->
<p align="center">
  <a href="https://github.com/evg4b/fisherman" title="fisherman">
    <img alt="fisherman logo" width="80%" src="https://raw.githubusercontent.com/evg4b/fisherman/refs/heads/master/.github/logo.svg">
  </a>
</p>
<p align="center">
  Small git hook management tool for developer.
</p>

## Overview

Fisherman is a lightweight, declarative Git hook manager that simplifies automation of your local Git workflows.
While many hook managers focus on basic tasks like running tests or linting code,
Fisherman enables more sophisticated hook configurations with minimal effort.

## Key Features

- **Declarative Configuration**: Define hooks using TOML, YAML, JSON files
- **Context-Aware Rules**: Create hooks that respond to branch names, file paths, and more
- **Variable Extraction**: Pull information from your environment to use in hook logic
- **Multiple Hook Types**: Support for all standard Git hooks (pre-commit, commit-msg, etc.)

See the [CLI Commands documentation](./CLI%20Commands.md) for more details on available commands and options.

## Learn More

- [CLI Commands](./CLI%20Commands) - Learn how to use fisherman commands
- [Configuration](./Configuration) - Learn how to configure fisherman
- [Rules](./Rules) - Learn how to use rules in fisherman
- [Examples of usage](./Examples%20of%20usage) - See more complex examples of fisherman usage