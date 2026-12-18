# Zammad Ticket Export (minvws/nl-rdo-zammad-api-export)

This can be used to export tickets from [Zammad](https://zammad.org) to HTML. Each ticket will have its own HTML file.

This is not intended as a backup or restore solution, it is only intended for archiving tickets.

You should not host this script at a location that is publicly available.

## Installation

### Requirements

- PHP ^8.2 (<https://www.php.net/manual/en/install.php>) with the `json` extension
- Composer (<https://getcomposer.org/download/>)
- A Zammad instance and a personal access token (see [Setup](#setup))

### Install

- Clone or download this project
- Run composer install:

    ```bash
    composer install --prefer-dist --no-interaction
    ```

  Or for a local install:

    ```bash
    php composer.phar install --prefer-dist --no-interaction
    ```

### Setup

- Copy `.env.example` to `.env`:

    ```bash
    cp .env.example .env
    ```

- Create a personal access token with the following permissions in Zammad:
  - admin.group
  - admin.ticket
  - admin.tag
  - ticket.agent or ticket.customer
- Set the Zammad URL and token in `.env` (see [Configuration](#configuration))

## Configuration

The tool reads its settings from the `.env` file in the project directory:

| Variable       | Description                     |
| -------------- | ------------------------------- |
| `ZAMMAD_URL`   | URL to your Zammad instance     |
| `ZAMMAD_TOKEN` | Access token for the Zammad API |

## Usage

Run from the project directory (the HTML templates are loaded from `./templates`):

```bash
php zamex.php export <path> [--percentage|-p <percentage>] [--group|-g <group>] [--exclude-group|-x <group>] [--search|-s <query>] [--verbose|-v]
```

where `group` is the Zammad group to export, or leave empty when all groups need to be exported. You can use multiple
groups. `--exclude-group` allows you to exclude certain groups (only makes sense without a `--group` option). It is
allowed to have multiple as well.

`path` is the actual path to store the ticket exports, and `--percentage` an optional value of how many tickets to
export. Note that ticket exports are deterministic (always the same tickets will be exported), and defaults to 100%.

`--search` is an optional search filter, or a more complex query like `"created_at:[2022-06-01 TO 2022-06-03]"`.

The verbose option displays more info.

The repository contains an example wrapper script,
[`run_export_example.com.sh.example`](./run_export_example.com.sh.example), that loads an environment file and
exports to a timestamped directory.

## Development

To work on this Zammad Export Tool, you'll need a Zammad instance for testing and development. You can connect the
export script to any Zammad API of your choice. For local development, it is possible to run Zammad locally using
Docker Compose. Full instructions can be found in the
[Zammad documentation](https://docs.zammad.org/en/latest/install/docker-compose.html).

**Note:** This setup is supported on Docker for Windows and Linux (amd64 architecture). At the time of writing, MacOS
under Apple Silicon is not officially supported.

**Important:** Zammad in Docker should only be used for development purposes. Avoid using this configuration in
production environments.

Run the code style check, tests and static analysis (PHP_CodeSniffer, PHPUnit, PHPStan and Psalm):

```bash
composer test
```

## Contributing

If you encounter any issues or have suggestions for improvements, please open an issue or submit a pull request on the
[GitHub repository](https://github.com/minvws/nl-rdo-zammad-api-export). For non-trivial changes, we recommend opening an issue first so
we can discuss your planned changes. This increases the chance that your pull request will be accepted.

Git commits must be signed: <https://docs.github.com/en/github/authenticating-to-github/signing-commits>

## License

This repository is released under the EUPL-1.2 license. See [LICENSE](./LICENSE) for details.

This repository follows the [REUSE Specification](https://reuse.software/spec-3.3/).
See [REUSE.toml](./REUSE.toml) for details.

## Part of iCore

This package is part of the iCore project.
