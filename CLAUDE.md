# VIS project

Laravel 12 and Filament 5; PHP constraint ^8.2, Tailwind 4 and Vite 7 with npm. Use composer.lock and package-lock.json as the source of installed versions. Vite 7 requires a compatible Node runtime (see package-lock.json). This site has a cPanel deployment configuration. Do not change production configuration or deploy without approval.

## Verification
- Composer: composer validate --strict; composer audit --locked.
- npm: npm ci and npm run build in an isolated environment; npm audit against the lockfile.
- PHP tests: php artisan test using the testing configuration in phpunit.xml (SQLite :memory:). Do not use production database credentials or alter tests just to pass.
- Check Laravel/Filament compatibility before upgrading. Keep patch/security fixes separate from major migrations.
- New dependency PRs should be independently reviewed with verification-reviewer. Preserve existing uncommitted changes. Never auto-merge or deploy.
