<!-- file generated with AI assistance: Claude Code - 2026-12-14 21:44:02 UTC -->

# Upgrading

[Documentation index](README.md) · [Package README](../README.md)

Steps for the releases that need action. All other changes are listed in the [CHANGELOG](../CHANGELOG.md).

## 0.3.x to 0.4.0

The bundle class is renamed from `Dmstr\SymfonySystemResources\SystemResourcesBundle` to `Dmstr\SymfonySystemResources\SymfonySystemResourcesBundle`, the name Symfony Flex derives from the namespace. Replace the class in `config/bundles.php`; there is no alias for the old name. Configuration and services are unchanged.

## 0.2.x to 0.3.0

The resources check permission attributes instead of `ROLE_ADMIN`, and PHP >= 8.5 is required.

1. Provide a voter for the attributes `sysres:messenger_read` and `sysres:migration_read`, see [permissions.md](permissions.md).
2. Grant both to your admin role in that voter's configuration, e.g. under `za7_core.permissions` as shown in [permissions.md](permissions.md).
3. Deploy the voter and the bundle together. Until both are in place, every request to the resources gets 403.

0.5.0 added `sysres:messenger_prune`; grant it as well if operators should prune.
