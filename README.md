<!-- file generated with AI assistance: Claude Code - 2026-06-09 19:27:00 UTC -->

# dmstr/symfony-system-resources-bundle

[![Packagist](https://img.shields.io/packagist/v/dmstr/symfony-system-resources-bundle)](https://packagist.org/packages/dmstr/symfony-system-resources-bundle) [![Tests](https://github.com/dmstr/symfony-system-resources-bundle/actions/workflows/tests.yml/badge.svg)](https://github.com/dmstr/symfony-system-resources-bundle/actions/workflows/tests.yml) [![License](https://img.shields.io/packagist/l/dmstr/symfony-system-resources-bundle)](LICENSE)

API Platform admin resources for two framework-internal tables: `messenger_messages` (Symfony Messenger Doctrine transport) and `doctrine_migration_versions` (Doctrine Migrations). Operators inspect queued and failed messages and the applied migrations through the API instead of a database shell, and delete old messages of a queue, usually the failure queue. Access is guarded by permission attributes, not by roles.

## Installation

Requirements: PHP >= 8.5, Symfony 7 with SecurityBundle, Messenger and ExpressionLanguage, API Platform 4, Doctrine ORM 3, Doctrine Migrations, [dmstr/openapi-json-schema-bundle](https://github.com/dmstr/openapi-json-schema-bundle) ^0.6. The tables `messenger_messages` and `doctrine_migration_versions` must already exist; the bundle maps them and manages no schema.

```bash
composer require dmstr/symfony-system-resources-bundle
```

Symfony Flex registers the bundle. Without Flex, add it and dmstr/openapi-json-schema-bundle to `config/bundles.php`:

```php
Dmstr\OpenApiJsonSchema\OpenApiJsonSchemaBundle::class => ['all' => true],
Dmstr\SymfonySystemResources\SymfonySystemResourcesBundle::class => ['all' => true],
```

## Configuration

The bundle has no configuration tree. What the application decides is who may use it: every operation checks one permission attribute.

| Permission | Grants |
|---|---|
| `sysres:messenger_read` | read Messenger messages |
| `sysres:migration_read` | read migration versions |
| `sysres:messenger_prune` | delete old messages of a queue |

The application needs a security voter that decides these attributes. Without one, every authenticated request gets 403, administrators included. [docs/permissions.md](docs/permissions.md) describes the voter contract and shows a minimal voter.

## Usage

```bash
# Read the failure queue
curl -H "Authorization: Bearer $TOKEN" \
  "https://example.com/api/admin/messenger_messages?queueName=failed"

# Count, then delete the failed messages older than 30 days
bin/console app:messenger-messages:prune --queue=failed --days=30 --dry-run
bin/console app:messenger-messages:prune --queue=failed --days=30
```

| Entry point | Purpose |
|---|---|
| `GET /api/admin/messenger_messages` | Messenger messages, filtered by queue and dates |
| `GET /api/admin/migration_versions` | applied migrations |
| `POST /api/admin/messenger_messages/prune` | delete old messages of one queue |
| `app:messenger-messages:prune` | CLI mirror of the prune operation |
| `PruneMessengerMessages` message | prune from the application's scheduler |

## Features

- Messenger messages as an admin resource, filtered by queue and dates, 25 per page ([docs/resources.md](docs/resources.md))
- Doctrine migration versions as an admin resource ([docs/resources.md](docs/resources.md))
- Pruning per queue via REST, CLI and scheduler message, in batches, with dry run ([docs/pruning.md](docs/pruning.md))
- One JSON Schema validates REST and CLI input and is published as the OpenAPI request body ([docs/pruning.md](docs/pruning.md))
- Permission attributes instead of roles, declared at a container tag ([docs/permissions.md](docs/permissions.md))
- Prune operation marked as custom action for admin UIs that list actions ([docs/pruning.md](docs/pruning.md))

## Documentation

Detailed documentation: [docs/README.md](docs/README.md). Changes per release: [CHANGELOG.md](CHANGELOG.md).

## License

MIT, see [LICENSE](LICENSE).
