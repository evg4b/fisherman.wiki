# Commands

This fisherman provides several commands to manage Git hooks.
Below are the available commands and their usage.

## Initialize Hooks

The `init` command initializes hooks for the repository.

### Usage

```sh
fisherman init [OPTIONS] [HOOKS]
```

### Options

- `-f`, `--force`: Force the initialization of the hooks (override existing hooks).

### Arguments

- `HOOKS`: Optional list of hooks to initialize. If not provided, all hooks will be initialized.

### Example

```sh
fisherman init --force
```

## Explain a Hook

The `explain` command explains the behavior of a specific hook.

### Usage

```sh
fisherman explain <HOOK>
```

### Arguments

- `HOOK`: The hook to explain. Must be one of the predefined hooks.

### Example

```sh
fisherman explain pre-commit
```

## Handle a Hook (INTERNAL)

The `handle` command handles a specific hook.

### Usage

```sh
fisherman handle <HOOK>
```

### Arguments

- `HOOK`: The hook to handle. Must be one of the predefined hooks.

### Example

```sh
fisherman handle pre-commit
```

## Common Options

All commands support the following common options:

- `-h`, `--help`: Print help information.
- `-V`, `--version`: Print version information.

## Running Commands

To run any of the commands, use the following format:

```sh
fisherman <COMMAND> [OPTIONS] [ARGUMENTS]
```

Replace `<COMMAND>`, `[OPTIONS]`, and `[ARGUMENTS]` with the appropriate command, options, and arguments as described above.