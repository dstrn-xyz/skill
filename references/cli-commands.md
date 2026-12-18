# command line interface reference

dframework provides a built in cli runner invoked with `dstrn <command>`. all commands except `dstrn init`, `dstrn help` (-h, `--help`, `dstrn help <command>`, `dstrn <command> --help`), and `dstrn version` (-v, `--version`) are gated and require execution within a valid dframework project directory containing `config/app.js`.

## project lifecycle

- `dstrn init <name>`: scaffolds a fresh dframework application
- `dstrn serve [--host=] [--port=]`: boots the development server with live reload and watcher
- `dstrn doctor [--json]`: installation and environment checklist (node, sqlite flag, app key, native addon, template cache)
- `dstrn test [target] [--watch] [--only] [--raw] [--reporter=]`: runs application tests using node native test runner (sets APP_ENV=testing)
- `dstrn tinker [code]`: interactive repl with all models, factories, facades, framework utilities, and tab autocomplete preloaded
- `dstrn key:generate [--force]`: generates and updates the 32 byte APP_KEY encryption key in .env (production runs are guarded; `--force` or tty confirmation is required there)
- `dstrn run <command>`: runs a user command from console/commands/ (resolves `${name}.js` or `${name}Command.js`, forwards options and arguments)
- `dstrn queue:work [--queue=] [--driver=] [--once]`: start processing background queue jobs as a daemon
- `dstrn queue:status [--queue=] [--driver=] [--json]`: displays worker pool health, pending jobs, failures, and retry backoffs
- `dstrn schedule:list [--json]`: lists registered scheduled tasks, intervals, next runs, and last exit statuses
- `dstrn dispatch <job> [--payload=json]`: runs a job directly in the current process with an optional json payload

## database and migrations

- `dstrn migrate`: runs all pending database migrations
- `dstrn migrate:status`: displays batch status of all migrations
- `dstrn migrate:rollback`: rolls back the latest migration batch
- `dstrn migrate:squash [--schema-path=] [--prune] [--force]`: squashes applied migrations into `database/schema/<driver>-schema.sql`
- `dstrn seed [seeder]`: executes database seeders
- `dstrn drop [--force]`: drops all tables in non production environments with confirmation prompt (`--force` skips tty confirmation; always blocked in production regardless of `--force`)
- `dstrn advisor`: analyzes database schemas and queries to recommend optimal indexes (supports --apply and --force)

## code generators

- `dstrn make:model <name>`: generates a model class in models/
- `dstrn make:migration <name>`: creates a timestamped migration file (infers table name from naming patterns like `create_users_table` or `add_role_to_users_table`)
- `dstrn make:seeder <name>`: creates a new seeder file exporting an async `run()` function, not a class (a default exported class is invoked as a plain function and throws, and a plain object default is silently skipped as missing `run()`); inside `run()` the transaction context is passed in and also installed as globals (`table`, `db`, `query`, `call`), so seeders use the `table('users').insert([...])` helper directly and chain sub seeders with `await call('OtherSeeder')`; the skip if table not empty guard covers helper, table builder, and model inserts only, so raw `query()` inserts bypass it
- `dstrn make:factory <name> [--model=]`: generates a model factory class in database/factories/
- `dstrn make:controller <name>`: generates a controller in controllers/
- `dstrn make:middleware <name>`: generates a middleware class in middlewares/
- `dstrn make:command <name>`: generates a console command in console/commands/ (appends Command suffix if omitted)
- `dstrn make:job <name>`: generates an asynchronous job class in jobs/
- `dstrn make:component <name>`: generates a client web component (`dComponent`) in `public/js/components/`
- `dstrn make:plugin <name>`: scaffolds a cross platform native plugin
- `dstrn make:test <name> [--feature|--browser|--unit]`: generates a test file in tests/feature/, tests/browser/, or tests/unit/

## system and certificates

- `dstrn logs:clear`: compresses matched logs into individual `.gz` files in `archives/` (`--archive`) or purges application log files
- `dstrn docs:publish`: copies framework documentation into the local project
- `dstrn deploy`: generates systemd unit and deployment files
- `dstrn cert <obtain|renew|status>`: manages tls certificates (requires an action; obtain and renew require `--domain=` and `--email=`; supports optional `--dir`)
- `dstrn cert:obtain --domain=<domain> --email=<email>`: provisions automated ssl certificates (both options required)
- `dstrn cert:renew --domain=<domain> --email=<email>`: renews installed ssl certificates (both options required)
- `dstrn cert:status`: checks validity and expiration of domain certificates

## native platforms

- `dstrn simulate <--ios|--android|--desktop> [--device=]`: runs the project in native mobile or desktop simulator (a platform flag is required; --device selects by name, udid or serial and prompts when multiple targets exist)
- `dstrn build <--ios|--android|--desktop>`: compiles production binaries for target platforms (a platform flag is required)
- `dstrn native:status`: inspects native project configuration and platform status
- dstrn native:update: reconciles runtime copies with the framework templates, keeping files you modified and reporting conflicts
- `dstrn native:doctor [--desktop|--android|--ios]`: verifies native toolchains and sdk installations (exits non zero if required or targeted platform checks fail)
- `dstrn native:clean`: cleans native build caches and derived data

## architecture and quality

- `dstrn graph`: analyzes application dependency graph and routes
- `dstrn lint`: checks the five architecture dependency rules only (controllers, models, and middlewares must not depend on controllers; routes must not depend directly on models; jobs must not be imported)
- `dstrn dead`: identifies unreachable scanned components (routes, socket wires, jobs, models, controllers, middlewares, and scheduled tasks); it does not scan views
- `dstrn architecture`: project quality score across architecture violations, unreachable dead code, and graph complexity
- `dstrn lang:lint [--strict]`: verifies translation keys and language parity across dictionaries