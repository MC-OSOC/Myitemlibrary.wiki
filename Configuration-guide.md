# Myitemlibrary Configuration Guide

This guide will walk you through the process of configuring the Myitemlibrary plugin for your Minecraft server. The main configuration file is `config.yml`, located in the plugin's folder.

## Table of Contents
1. [Database Configuration](#database-configuration)
2. [Language Settings](#language-settings)
3. [API Configuration](#api-configuration)
5. [DoS Protection](#dos-protection)

## Database Configuration

Myitemlibrary supports both MySQL and local SQLite databases. Choose the option that best fits your server's needs.

```yaml
c-database-mode: "MySQL"  # Options: "MySQL" or "Local"

c-database:
  host: "localhost"
  port: 3306
  username: "your_username"
  password: "your_password"
  database: "myitemlibrary"
```

- For MySQL, fill in the connection details as shown above.
- For local SQLite, simply set `c-database-mode` to "Local". The plugin will create a `database.db` file in its folder.

## Language Settings

Myitemlibrary supports multiple languages. Set your preferred default language and add custom language files as needed.

```yaml
default-language: "en_US"
```

To add a custom language:
1. Create a new YAML file in the `plugins/Myitemlibrary/lang/` folder (e.g., `fr_FR.yml`).
2. Copy the contents of `en_US.yml` and translate the messages.
3. Set `default-language` to your new language code.

## API Configuration

Configure the built-in REST API for integration with external systems or webshops.

```yaml
c-api:
  c-api-enable: false
  c-api-host: "0.0.0.0"
  c-api-port: 1558
  c-api-key: "your_secret_api_key"
  
  cors:
    allow-origin: "*"
    allow-methods: "GET,POST,PUT,DELETE,OPTIONS"
    allow-headers: "*"
    allow-credentials: true
    max-age: 1800
  
  security:
    content-type-options: "nosniff"
    strict-transport-security: "max-age=31536000; includeSubDomains"
```

- Set `c-api-enable` to `true` to activate the API.
- Change `c-api-key` to a secure, unique string to authenticate API requests.
- Adjust CORS settings as needed for your specific integrations.

## DoS Protection

Configure protection against potential Denial of Service attacks on the API.

```yaml
dos-protection:
  enabled: true
  max-requests-per-minute: 100
  request-time-window-ms: 60000
  max-request-size-bytes: 1048576
```

- Adjust these settings based on your expected API usage and server capabilities.

## Saving Changes

After modifying the `config.yml` file:
1. Save the file.
2. Restart your server or use the `/my-library-reload` command in-game (requires OP permissions).

Remember to back up your configuration file before making significant changes. If you encounter any issues, refer to the default `config.yml` file or seek support on our forums.