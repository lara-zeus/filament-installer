<h1 align="center">Lara Zeus Filament Installer</h1>

<h3 align="center">CLI installer for creating a new Laravel application pre-configured with Filament.</h3>

<p align="center">
  <a href="https://demo.larazeus.com">Live Demo</a>
  ·
  <a href="https://larazeus.com/docs/installer">Documentation</a>
  ·
  <a href="https://discord.com/channels/883083792112300104">Discord</a>
  ·
  <a href="https://github.com/lara-zeus/filament-installer/issues">Report Issue</a>
</p>

<p align="center">

[![Latest Version on Packagist](https://img.shields.io/packagist/v/lara-zeus/core.svg?color=yellow&style=flat-square&label=Zeus-Core&logo=data:image/png;base64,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)](https://packagist.org/packages/lara-zeus/core)
[![Latest Version on Packagist](https://img.shields.io/packagist/v/lara-zeus/installer.svg?style=flat-square)](https://packagist.org/packages/lara-zeus/installer)
[![Tests](https://img.shields.io/github/actions/workflow/status/lara-zeus/filament-installer/run-tests.yml?label=tests&style=flat-square&branch=1.x)](https://github.com/lara-zeus/filament-installer/actions?query=workflow%3Arun-tests+branch%3A1.x)
[![Code Style](https://img.shields.io/github/actions/workflow/status/lara-zeus/filament-installer/fix-php-code-style-issues.yml?label=code-style&style=flat-square&branch=1.x)](https://github.com/lara-zeus/filament-installer/actions?query=workflow%3Afix-php-code-style-issues+branch%3A1.x)
[![Total Downloads](https://img.shields.io/packagist/dt/lara-zeus/installer.svg?style=flat-square)](https://packagist.org/packages/lara-zeus/installer)
[![Total Stars](https://img.shields.io/github/stars/lara-zeus/filament-installer?style=flat-square)](https://github.com/lara-zeus/filament-installer)
[![Plumb score](https://plumbphp.dev/badges/lara-zeus/installer/composite.svg)](https://plumbphp.dev/lara-zeus/installer)

</p>

<p align="center">
  <em>If you find Installer useful, please consider giving it a star ⭐</em>
</p>

---

## Table of Contents

- [Overview](#overview)
- [Support Filament](#support-filament)
- [Features](#features)
- [Compatibility & Requirements](#compatibility--requirements)
- [Quick Start](#quick-start)
- [Testing & Quality Checks](#testing--quality-checks)
- [Support & Community](#support--community)
- [Contributing & Security](#contributing--security)
- [Credits & License](#credits--license)

---

## Overview

**Lara Zeus Filament Installer** is a fork of the [Laravel Installer](https://github.com/laravel/installer) extended to install [Filament](https://filamentphp.com), set up a default `admin` panel, and create an initial admin user automatically.

---

## Support Filament

<a href="https://github.com/sponsors/danharrin">
  <img alt="Sponsor Filament" src="https://larazeus.com/images/filament-sponsor-banner.webp" />
</a>

---

## Features

- **New Laravel App** — Scaffolds a fresh Laravel application directly from the CLI.
- **Filament Setup** — Installs Filament and creates a default `admin` panel automatically.
- **Database & Initial User** — Configures the database and creates an initial admin user (`admin@app.com` / `password`).

---

## Compatibility & Requirements

- **PHP**: `^8.2`
- **Laravel**: `^10.20 | ^11.0 | ^12.0 | ^13.0`

---

## Quick Start

> [!TIP]
> Want a pre-configured starter project? Check out the [Zeus Starter Kit](https://github.com/lara-zeus/zeus).

### 1. Install Globally via Composer

```bash
composer global require lara-zeus/installer
```

### 2. Create a New Application

Run the CLI command from your terminal and follow the interactive prompts:

```bash
filament new app
```

For additional options and details, see the **[Full Documentation](https://larazeus.com/docs/installer)**.

---

## Testing & Quality Checks

To run the test suite and static analysis locally:

```bash
# Run PHPUnit test suite
vendor/bin/phpunit

# Run PHPStan static analysis
vendor/bin/phpstan analyse
```

---

## Support & Community

- **Documentation**: [larazeus.com/docs/installer](https://larazeus.com/docs/installer)
- **Live Demo**: [demo.larazeus.com](https://demo.larazeus.com)
- **Discord**: [Join our Discord server](https://discord.com/channels/883083792112300104)
- **GitHub Issues**: [Open an issue](https://github.com/lara-zeus/filament-installer/issues)
- **Contact**: [larazeus.com/contact-us](https://larazeus.com/contact-us)

---

## Contributing & Security

- **Changelog**: See [CHANGELOG.md](CHANGELOG.md) for recent releases and changes.
- **Contributing**: See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on submitting pull requests.
- **Security**: If you discover a security vulnerability, please email `info@larazeus.com` instead of using the public issue tracker.

---

## Credits & License

- [Lara Zeus (Ash)](https://github.com/atmonshi)
- [All Contributors](../../contributors)

Licensed under the **MIT License**. See [LICENSE.md](LICENSE.md) for details.
