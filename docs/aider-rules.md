# Aider Rules for This Django Project

## Code Style

- Use Python 3.11+ and Django 5.x conventions.
- Follow PEP8 and Django best practices.
- Use type hints on important functions where practical.

## Django Conventions

- Keep business logic in services or models, not views when possible.
- Use class-based views for anything non-trivial.
- Group related code into Django apps by domain (e.g., `accounts`, `inventory`).

## Aider Behavior

- Make small, reviewable commits.
- When you create new models, also:
  - Add them to `admin.py`.
  - Create initial migrations.
- When you add URLs, update `config/urls.py` and app `urls.py`.
- Update `docs/project_memory.md` when you introduce new major components.
