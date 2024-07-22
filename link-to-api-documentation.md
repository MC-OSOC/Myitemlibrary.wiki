# Myitemlibrary API Documentation

This document provides comprehensive information about the Myitemlibrary REST API. The API allows external applications to interact with the Myitemlibrary plugin, enabling functionalities such as item management, player inventory manipulation, and integration with webshops.

## Table of Contents
1. [Authentication](#authentication)
2. [Base URL](#base-url)
3. [Endpoints](#endpoints)
   - [Get Player Items](#get-player-items)
   - [Add Item](#add-item)
   - [Add Item to All Players](#add-item-to-all-players)
   - [Add Item to Online Players](#add-item-to-online-players)
   - [Get All Items](#get-all-items)
   - [Get Specific Item](#get-specific-item)
   - [Delete Item](#delete-item)
4. [Error Handling](#error-handling)
5. [Rate Limiting](#rate-limiting)

## Authentication

All API requests must include an API key in the `X-API-Key` header.

Example:
```
X-API-Key: your_api_key_here
```

## Base URL

The base URL for all API endpoints is:

```
http://<your_server_ip>:<api_port>
```

Replace `<your_server_ip>` with your server's IP address or domain, and `<api_port>` with the port specified in your configuration (default is 1558).

## Endpoints

### Get Player Items

Retrieves all items for a specific player.

- **URL**: `/items/{playerName}`
- **Method**: GET
- **URL Params**: 
  - `playerName`: The name of the player

**Response**:
```json
[
  {
    "id": 1,
    "itemName": "Diamond Sword",
    "itemDisplay": "Excalibur",
    "description": "A legendary sword",
    "player": "Steve",
    "enable": true,
    "command": "give <player> diamond_sword 1",
    "used": 0
  },
  ...
]
```

### Add Item

Adds a new item to a player's inventory.

- **URL**: `/add-item`
- **Method**: POST
- **Data Params**:
  ```json
  {
    "item_name": "Golden Apple",
    "item_display": "Healing Apple",
    "description": "Restores health",
    "player": "Alex",
    "command": "give <player> golden_apple 1",
    "used": 0
  }
  ```

**Response**:
```json
{
  "message": "Item added successfully"
}
```

### Add Item to All Players

Adds an item to all players who have ever joined the server.

- **URL**: `/add-item-all`
- **Method**: POST
- **Data Params**: Same as [Add Item](#add-item)

**Response**:
```json
{
  "message": "Item added for X players"
}
```

### Add Item to Online Players

Adds an item to all currently online players.

- **URL**: `/add-item-online`
- **Method**: POST
- **Data Params**: Same as [Add Item](#add-item)

**Response**:
```json
{
  "message": "Item added for X online players"
}
```

### Get All Items

Retrieves all items in the database.

- **URL**: `/items`
- **Method**: GET

**Response**: Array of items (same format as [Get Player Items](#get-player-items))

### Get Specific Item

Retrieves details for a specific item.

- **URL**: `/item/{itemId}`
- **Method**: GET
- **URL Params**:
  - `itemId`: The ID of the item

**Response**: Single item object

### Delete Item

Deletes a specific item.

- **URL**: `/item/{itemId}`
- **Method**: DELETE
- **URL Params**:
  - `itemId`: The ID of the item to delete

**Response**:
```json
{
  "message": "Item deleted successfully"
}
```

## Error Handling

The API uses standard HTTP response codes to indicate the success or failure of requests. In case of an error, a JSON response will be returned with an error message.

Example error response:
```json
{
  "error": "Invalid API key"
}
```

Common error codes:
- 400: Bad Request
- 401: Unauthorized (invalid API key)
- 404: Not Found
- 429: Too Many Requests (rate limit exceeded)
- 500: Internal Server Error

## Rate Limiting

The API implements rate limiting to prevent abuse. By default, it allows 100 requests per minute per IP address. If you exceed this limit, you'll receive a 429 error.

For the most up-to-date information on rate limits, please refer to the [Configuration Guide](link-to-configuration-guide).