# Myitemlibrary Configuration Guide

This guide will walk you through the process of configuring the Myitemlibrary plugin for your Minecraft server. The main configuration file is `config.yml`, located in the plugin's folder.

## Table of Contents
1. [Database Configuration](#database-configuration)
2. [API Configuration](#api-configuration)
3. [Language Settings](#language-settings)

## Database Configuration

Myitemlibrary supports both MySQL and local SQLite databases. Choose the option that best fits your server's needs.

```yaml
c-database-mode: Local  # Options: "Local" or "MySQL"

# MySQL Settings (MySQL Mode Only)
c-database:
  host: "0.0.0.0"
  port: 3306
  username: ""
  password: ""
  database: ""
```

- For local SQLite, set `c-database-mode` to "Local". The plugin will create a database file in its folder.
- For MySQL, set `c-database-mode` to "MySQL" and fill in the connection details in the `c-database` section.

## API Configuration

Configure the built-in REST API for integration with external systems or webshops.

```yaml
c-api:
  c-api-enable: false
  c-api-host: 0.0.0.0
  c-api-port: 1558
  c-api-key: ""

# DoS Protection Settings
c-api-dos-protection:
  enabled: true
  max-requests-per-minute: 100
  request-time-window-ms: 60000
  max-request-size-bytes: 1048576  # 1 MB

c-cors:
  allow-origin: "*"
  allow-methods: "GET,POST,PUT,DELETE,OPTIONS"
  allow-headers: "*"
  allow-credentials: true
  max-age: 1800

c-security:
  content-type-options: "nosniff"
  strict-transport-security: "max-age=31536000; includeSubDomains"
```

- Set `c-api-enable` to `true` to activate the API.
- Change `c-api-key` to a secure, unique string to authenticate API requests.
- The `c-api-dos-protection` section configures protection against potential Denial of Service attacks:
  - `enabled`: Set to `true` to enable DoS protection.
  - `max-requests-per-minute`: Maximum number of requests allowed per minute from a single IP.
  - `request-time-window-ms`: The time window in milliseconds for rate limiting.
  - `max-request-size-bytes`: Maximum allowed size of a single request in bytes.
- Adjust CORS settings in the `c-cors` section as needed for your specific integrations.
- The `c-security` section provides additional security headers for API responses.

## Language Settings

Myitemlibrary supports multiple languages. Set your preferred default language.

```yaml
default-language: en_US
```

To add a custom language:
1. Create a new YAML file in the `plugins/Myitemlibrary/lang/` folder (e.g., `fr_FR.yml`).
2. Copy the contents of `en_US.yml` and translate the messages.
3. Set `default-language` to your new language code.

## Saving Changes

After modifying the `config.yml` file:
1. Save the file.
2. Restart your server or use the `/my-library-reload` command in-game (requires OP permissions).

Remember to back up your configuration file before making significant changes. If you encounter any issues, refer to the default `config.yml` file or seek support on our forums.