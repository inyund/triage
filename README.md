# Triage

A helpdesk and ticketing system built with PHP 8.5, Laravel 13, Livewire and PostgreSQL. Customers raise tickets, agents work them from a prioritised queue, and admins manage people and structure.

Triage is a learning project and a portfolio piece. It is built in public, milestone by milestone.

## Status

Early development. The foundation is in place: authentication (email verification, two-factor, passkeys), the Livewire starter kit, and a PostgreSQL setup. Ticket features are not built yet.

## Planned features

- Ticket lifecycle: create, categorise, prioritise, assign, reply, resolve, close, reopen
- Three roles: customer, agent, admin
- Public replies and internal agent-only notes, with file attachments
- Queued email notifications
- Search, filters and a statistics dashboard
- Per-ticket activity log and scheduled auto-close
- REST API with token authentication

## Tech stack

| Layer | Choice |
|---|---|
| Language and framework | PHP 8.5, Laravel 13 |
| Frontend | Livewire, Flux, Tailwind CSS 4, Vite |
| Database | PostgreSQL 18 |
| Testing and quality | Pest, Pint, Larastan (PHPStan level 7) |

## Getting started

Requirements: PHP 8.5, Composer, Node.js, and a running PostgreSQL 18 database.

```bash
git clone https://github.com/inyund/triage.git
cd triage
cp .env.example .env
```

Set the `DB_*` values in `.env` for your PostgreSQL database, then:

```bash
composer setup
```

On macOS, [Laravel Herd](https://herd.laravel.com) serves the app at `http://triage.test` after `herd link triage`.

## Quality checks

```bash
composer test
```

Runs code style (Pint), static analysis (PHPStan) and the Pest test suite.

## Contributing

This is a personal learning project and is not accepting contributions at the moment.

## License

Released under the [MIT License](LICENSE).
