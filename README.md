# JSON Server Mock API

A simple mock API server using JSON Server with custom routing and configuration.

## Features

- Single configuration file (`server.js`) for all server setup
- Custom route rewriting for clean API endpoints
- Support for multiple HTTP methods (GET, POST, PUT, PATCH, DELETE)
- Automatic timestamping for new posts

## Setup

1. Install dependencies (choose one option):

   **Option 1: Global installation** (recommended for command line use):
   ```bash
   npm install -g json-server@0.17.4
   ```

   **Option 2: Local installation** (for project-specific use):
   ```bash
   npm install --save-dev json-server@0.17.4
   ```
   Then use with `npx json-server` or add to your `package.json` scripts.

2. Start the server:
   ```bash
   node server.js
   ```

## Available Endpoints

### Security Groups
- `GET /arc/api/securitygroup` - Get all security groups
- `GET /arc/api/securitygroup/1` - Get security group with ID 1
- `GET /arc/api/securitygroup?id=1` - Get security group with ID 1 (query param)

### Recent Tables
- `GET /discovery/api/table/recent` - Get recent tables

### Development

The server configuration is centralized in `server.js`, which includes:
- Middleware setup
- Route rewriting
- Custom request handling
- Server initialization

### Database

The mock data is stored in `db.json`. You can modify this file to add or update test data.
