<!-- file generated with AI assistance: Claude Code - 2026-12-14 21:44:02 UTC -->

# Resources

[Documentation index](README.md) · [Package README](../README.md)

Both resources live under the route prefix `/admin` and appear under the OpenAPI tag `System`. With API Platform's usual `/api` prefix the routes are `/api/admin/...`. The entities are mapped `readOnly`: the bundle never writes a row through Doctrine ORM, and the only deletion is the [prune operation](pruning.md), which uses DBAL.

The schema of both tables belongs to Symfony Messenger and Doctrine Migrations. The entities declare only the columns that ORM needs; do not generate migrations from them. If your schema tool compares the mapping with the database, exclude both tables from it.

## MessengerMessage

| | |
|---|---|
| Routes | `GET /admin/messenger_messages`, `GET /admin/messenger_messages/{id}`, `POST /admin/messenger_messages/prune` |
| Table | `messenger_messages` |
| Permission | `sysres:messenger_read` (reads), `sysres:messenger_prune` (prune) |
| Pagination | 25 items per page |

| Field | Column | Type |
|---|---|---|
| `id` | `id` | bigint, as string |
| `body` | `body` | text, the serialized envelope |
| `headers` | `headers` | text, JSON |
| `queueName` | `queue_name` | string |
| `createdAt` | `created_at` | datetime |
| `availableAt` | `available_at` | datetime |
| `deliveredAt` | `delivered_at` | datetime, null until a worker picked the message up |

Filters:

- `queueName`: exact match, e.g. `?queueName=failed`
- `createdAt`, `availableAt`, `deliveredAt`: date ranges, e.g. `?createdAt[before]=2026-12-01`

## MigrationVersion

The entity class is `DoctrineMigrationVersion`; the API short name is `MigrationVersion`.

| | |
|---|---|
| Routes | `GET /admin/migration_versions`, `GET /admin/migration_versions/{version}` |
| Table | `doctrine_migration_versions` |
| Permission | `sysres:migration_read` |
| Pagination | API Platform default |

| Field | Column | Type |
|---|---|---|
| `version` | `version` | string, the migration class name |
| `executedAt` | `executed_at` | datetime, nullable |
| `executionTime` | `execution_time` | integer in milliseconds, nullable |

Migrations are still executed with `doctrine:migrations:migrate`; the resource only shows the log.

See also: [pruning.md](pruning.md), [permissions.md](permissions.md)
