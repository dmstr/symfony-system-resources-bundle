<!-- file generated with AI assistance: Claude Code - 2026-12-14 21:44:02 UTC -->

# Development

[Documentation index](README.md) · [Package README](../README.md)

PHPUnit runs in a CLI-only container with PHP 8.5 and `pdo_sqlite`; no host PHP and no database server are needed:

```bash
docker compose run --rm php
```

The container runs `composer install` and then `vendor/bin/phpunit`. The same suite runs on GitHub Actions (`.github/workflows/tests.yml`) for pushes to `main`, `master` and `feature/**` and for pull requests.

The tests use `tests/Fixtures/MapPermissionVoter.php`, a dependency-free voter that follows the contract described in [permissions.md](permissions.md).
