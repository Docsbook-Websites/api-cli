# Usage

```
hostinger <group> <subgroup> <verb> [args] [flags]
```

## Examples

```sh
hostinger billing catalog list
hostinger vps virtual-machines list
hostinger vps vm start 123          # vm is an alias for virtual-machines
hostinger dns records list example.com
```

## Output format

Output defaults to a table. Change it with `--format json|table|tree`.

## Full command reference

The complete list of commands is generated per API operation and lives in the repository's [docs/](https://github.com/hostinger/api-cli/tree/main/docs) directory, with `manifest.json` mapping every API operation to its CLI command.
