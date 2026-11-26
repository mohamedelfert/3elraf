# 3elraf

CodeIgniter-based book/library-style application with a public-facing area and an admin control panel.

## Confirmed scope

Admin controllers/models cover adverts, books, cities, sections, users, privileges, favorites, book requests and reviews. The tree includes separate admin application config/routes and public/admin views. Confirm public workflows and schema from the full repository.

## Technology

PHP, CodeIgniter 3, MySQL

## Local setup

Configure CodeIgniter database and base URL settings in the admin/application/config files, import the SQL schema if present, and configure web-server rewrite rules for the CodeIgniter entry point. Never commit production database credentials.

## Configuration and security

- Keep credentials, API tokens, SMTP passwords, database passwords and production URLs out of Git.
- Use environment variables or the application's documented secret-management mechanism.
- Review upload paths, file permissions, authentication and authorization before production deployment.
- Do not use production data or live payment credentials in a local development environment.

## Verification status

This README is based on the tracked repository structure and source files reviewed for this documentation pass. It does not claim that the application was installed, that migrations or tests were executed, or that external integrations were verified. Confirm version-specific commands and environment requirements against the current checkout before deployment.

## Repository

- GitHub: https://github.com/mohamedelfert/3elraf
- Default branch observed during review: `master`
