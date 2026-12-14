<!-- file generated with AI assistance: Claude Code - 2026-12-14 21:44:02 UTC -->

# Pruning Messenger messages

[Documentation index](README.md) · [Package README](../README.md)

The Doctrine transport deletes a message once it is handled. What accumulates in `messenger_messages` is mostly the failure transport's queue: every failed message with its stack trace. The bundle deletes the messages of **one** queue that were created more than `days` days ago.

`queueName` is required and has no default, because pruning a working queue deletes work that was never done. If a working queue grows, the workers do not keep up; pruning does not solve that.

## Entry points

All three share the service `MessengerMessagePruner`.

### REST

`POST /api/admin/messenger_messages/prune`, operation name `messenger_message_prune`, permission `sysres:messenger_prune`.

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"queueName": "failed", "days": 30, "dryRun": true}' \
  https://example.com/api/admin/messenger_messages/prune
```

Response, status 200, with these properties (in the default JSON-LD format next to `@context`, `@id` and `@type`):

```json
{"queueName": "failed", "days": 30, "before": "2026-11-14T21:44:02+00:00", "deleted": 412, "dryRun": true}
```

`before` is the cut-off: messages created before it are deleted. In a dry run `deleted` is the number that would be deleted.

### CLI

```bash
bin/console app:messenger-messages:prune --queue=failed [--days=30] [--dry-run]
```

The options are validated against the same schema as the REST body; invalid input exits with code 2.

### Scheduler

The message `Dmstr\SymfonySystemResources\Message\PruneMessengerMessages` runs a prune, never as a dry run. Its handler logs the result at level `info`. In a Symfony Scheduler schedule:

```php
use Dmstr\SymfonySystemResources\Message\PruneMessengerMessages;
use Symfony\Component\Scheduler\RecurringMessage;

RecurringMessage::every('1 day', new PruneMessengerMessages('failed', days: 30));
```

## Input schema

The schema is `src/Entity/MessengerMessage/prune.input.json`. dmstr/openapi-json-schema-bundle validates REST and CLI input against it and publishes it as the OpenAPI request body; the bundle registers its own input-schema resolver (`dmstr_system_resources.input_schema_resolver`) for it.

| Property | Type | Default | Rule |
|---|---|---|---|
| `queueName` | string | none, required | 1-190 characters |
| `days` | integer | 30 | at least 1 |
| `dryRun` | boolean | `false` | |

Unknown properties are rejected.

## Behaviour

- Deletes in batches of 1000 ids until no matching row is left, so a large table is not locked by one statement.
- A dry run runs one `COUNT(*)` and deletes nothing.
- On MySQL the first run on a large table writes every deleted row to the binary log. Check the free disk space and start with a dry run. `OPTIMIZE TABLE messenger_messages` returns the freed space to the file system afterwards.

## Custom action marker

The operation carries `extraProperties: ['custom_action' => true]`. Consumers that classify custom actions by this key, such as [dmstr/api-platform-utils-bundle](https://github.com/dmstr/api-platform-utils-bundle) 0.8 and later, list it as an action in the Hydra documentation, so an admin UI shows it in its actions menu. Other consumers ignore the key.

See also: [resources.md](resources.md), [permissions.md](permissions.md)
