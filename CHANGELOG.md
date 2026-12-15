<!-- file generated with AI assistance: Claude Code - 2026-10-28 00:56:44 UTC -->

# Changelog

All notable changes to this bundle. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [SemVer](https://semver.org/) and come from the Git tags.

## [Unreleased]

### Added

- `LICENSE` file (MIT, as declared in `composer.json`).

### Changed

- README restructured into Introduction, Installation, Configuration, Usage and Features; the details moved to `docs/` (resources, pruning, permissions, upgrading, development).
- The package description no longer says read-only.
- The test fixture uses the Doctrine default migrations namespace.

### Fixed

- `symfony/expression-language` is a runtime requirement: every operation uses a `security` expression, and without the package API Platform answered each request with 500. It was only a dev dependency.

## [0.6.1] - 2026-12-15

### Changed

- Requires `dmstr/openapi-json-schema-bundle` `^0.7.0`; `^0.6.0` is no longer allowed. Invalid input of the prune operation `messenger_message_prune` and of its command is therefore rejected with the dependency's `Dmstr\OpenApiJsonSchema\Exception\InputValidationException` instead of Symfony's `UnprocessableEntityHttpException`, malformed JSON with `MalformedInputException` instead of `BadRequestHttpException`. Status codes (422, 400) and message texts are unchanged, so REST responses and the command output are the same; code that catches the two Symfony classes or `HttpException` around the operation no longer matches (`HttpExceptionInterface` and `\RuntimeException` still do).

## [0.6.0] - 2026-11-27

### Changed

- The prune operation `POST /api/admin/messenger_messages/prune` (operation `messenger_message_prune`) now carries `extraProperties: ['custom_action' => true]`. Applications on `dmstr/api-platform-utils-bundle` 0.8, which classifies custom actions by this marker only ([0.8.0 changelog](https://github.com/dmstr/api-platform-utils-bundle/blob/0.8.0/CHANGELOG.md#080-2026-11-26)), get the prune action back in the Hydra documentation (`schema:Action`) and thereby in an admin UI's actions menu; under 0.6 and 0.7 the key is ignored and nothing changes. Pruning itself is unchanged, and the bundle still does not require api-platform-utils-bundle.

## [0.5.1] - 2026-11-26

### Changed

- Requires `dmstr/openapi-json-schema-bundle` ^0.6.0 (was ^0.5.0). The bundle only uses `InputSchemaValidator` and `OperationInputSchemaResolver`, which are unchanged in 0.6.0, so there is no behaviour change in this bundle.

## [0.5.0] - 2026-11-24

### Added

- Pruning of Messenger messages per queue: `POST /api/admin/messenger_messages/prune` (operation `messenger_message_prune`, input schema `src/Entity/MessengerMessage/prune.input.json` with the required `queueName`, `days`, default 30, and `dryRun`), its CLI mirror `app:messenger-messages:prune --queue --days --dry-run` and the message `PruneMessengerMessages` for a scheduler. Deletes in batches; the queue is always explicit.
- Permission `sysres:messenger_prune`, registered for za7-core next to the read permissions.
- The bundle registers its own input-schema resolver (`dmstr_system_resources.input_schema_resolver`) for the schemas next to its entities.

### Changed

- Requires `dmstr/openapi-json-schema-bundle` ^0.5.0 (`InputSchemaValidator`) and `symfony/console`; the test runner installs `pdo_sqlite`.

## [0.4.0] - 2026-10-29

### Changed

- **BREAKING:** the bundle class is renamed from `Dmstr\SymfonySystemResources\SystemResourcesBundle` to `Dmstr\SymfonySystemResources\SymfonySystemResourcesBundle`. Symfony Flex registers a bundle without its own recipe only under the class name it derives from the PSR-4 namespace (`Dmstr\SymfonySystemResources` → `SymfonySystemResourcesBundle`); under the old name a new application never got the bundle in `config/bundles.php`, and with the za7-core default permission map the container build then failed with `Unknown permissions`. The configuration key and all services are unchanged.

### Migration

Replace `Dmstr\SymfonySystemResources\SystemResourcesBundle::class` with `Dmstr\SymfonySystemResources\SymfonySystemResourcesBundle::class` in `config/bundles.php`. There is no alias for the old name.

## [0.3.0] - 2026-10-29

### Changed

- **BREAKING**: Both resources require a permission attribute instead of a role: `/api/admin/messenger_messages` requires `sysres:messenger_read`, `/api/admin/migration_versions` requires `sysres:migration_read`. 0.2.x required the Symfony role `ROLE_ADMIN`. Without a voter that handles the attributes and a map that grants them, every request now gets 403, administrators included. Routes, filters, pagination and the OpenAPI tag `System` are unchanged.
- **BREAKING**: PHP >= 8.5 is required.

### Added

- Both permissions are registered at the container tag `za7_core.permission` through the carrier class `Dmstr\SymfonySystemResources\Security\SystemResourcesPermissions`; the voter and the permission-to-role map come from `hrzg/za7-core`.
- Bundle service configuration in `config/services.yaml`.
- New dependencies `symfony/security-bundle` (without a registered SecurityBundle API Platform ignores `security` and the resources would be open) and `symfony/yaml`.

### Migration

Use the za7-core release that ships the permission voter, map `sysres:messenger_read` and `sysres:migration_read` to your admin role under `za7_core.permissions`, and roll out both together. Applications without za7-core need their own voter for the two attributes.

## [0.2.0] - 2026-06-14

### Changed

- OpenAPI tag `System` replaces `ZA7 Core`.
- PHP >= 8.4 is required.

### Added

- PHPUnit tests with a CLI-only Docker Compose runner and a GitHub Action.
- `CLAUDE.md` with the repository's language policy.

## [0.1.1] - 2026-06-11

### Added

- OpenAPI tag `ZA7 Core` on both resources.

## [0.1.0] - 2026-06-10

### Added

- Initial release: `MessengerMessage` and `DoctrineMigrationVersion` as read-only API Platform resources under `/admin`.

[Unreleased]: https://github.com/dmstr/symfony-system-resources-bundle/compare/0.6.1...HEAD
[0.6.1]: https://github.com/dmstr/symfony-system-resources-bundle/compare/0.6.0...0.6.1
[0.6.0]: https://github.com/dmstr/symfony-system-resources-bundle/compare/0.5.1...0.6.0
[0.5.1]: https://github.com/dmstr/symfony-system-resources-bundle/compare/0.5.0...0.5.1
[0.5.0]: https://github.com/dmstr/symfony-system-resources-bundle/compare/0.4.0...0.5.0
[0.4.0]: https://github.com/dmstr/symfony-system-resources-bundle/compare/0.3.0...0.4.0
[0.3.0]: https://github.com/dmstr/symfony-system-resources-bundle/compare/0.2.0...0.3.0
[0.2.0]: https://github.com/dmstr/symfony-system-resources-bundle/compare/0.1.1...0.2.0
[0.1.1]: https://github.com/dmstr/symfony-system-resources-bundle/compare/0.1.0...0.1.1
[0.1.0]: https://github.com/dmstr/symfony-system-resources-bundle/releases/tag/0.1.0
