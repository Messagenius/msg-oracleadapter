# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an Oracle Storage Adapter for Parse Server that enables Parse Server to use Oracle Database as its backend storage. The adapter uses Oracle's SODA (Simple Oracle Document Access) API to store Parse objects as JSON documents in Oracle Database 23ai or later, including Autonomous Database.

**Key requirement**: This adapter is designed to be cloned into a Parse Server installation at `src/Adapters/Storage/Oracle/` (not standalone).

## Architecture

### Core Components

The adapter consists of four main modules:

1. **OracleStorageAdapter.js** (~1300 lines)
   - Main adapter class implementing Parse Server's StorageAdapter interface
   - Manages connection pool to Oracle Database using `oracledb.createPool()`
   - Coordinates between schema management and collection operations
   - Key methods: `connect()`, `createClass()`, `find()`, `create()`, `update()`, `deleteObjectsByQuery()`

2. **OracleCollection.js** (~1400 lines)
   - Wraps Oracle SODA Collection for Parse object operations
   - Handles CRUD operations on JSON documents
   - Manages collection-level indexes
   - Supports both JSON (23ai+) and BLOB (pre-23ai) storage via `ORACLEDB_VERSION` env var
   - Uses UUID-based key assignment for documents

3. **OracleSchemaCollection.js** (~410 lines)
   - Manages Parse schema metadata in the `_SCHEMA` collection
   - Handles schema evolution (adding fields, updating indexes)
   - Converts between Parse schema types and Oracle storage types

4. **OracleTransform.js** (~1670 lines)
   - Bidirectional transformation between Parse queries/objects and Oracle SODA format
   - Handles Parse-specific fields (objectId → _id, pointers, relations)
   - Query translation for Parse operators ($eq, $gt, $in, $regex, etc.)
   - Special handling for `$containedBy` queries

### Data Storage Model

- Parse classes → Oracle SODA collections
- Parse objects → JSON documents with metadata columns:
  - `ID` (UUID, primary key)
  - `JSON_DOCUMENT` (JSON or BLOB depending on Oracle version)
  - `VERSION` (UUID for optimistic locking)
  - `LAST_MODIFIED` (timestamp)
  - `CREATED_ON` (timestamp)

### Connection Management

The adapter maintains a single connection pool (`poolAlias: 'parse'`) with:
- Pool size: 3-100 connections
- Connection string format: `oracledb://username:password@host:port/servicename`
- Requires Oracle Instant Client libraries (location via `ORACLE_CLIENT_LOCATION` env var)

## Development Setup

### Prerequisites

1. Parse Server 7.3.0+ cloned locally
2. Oracle Instant Client installed
3. Oracle Database 23ai (local Docker or cloud Autonomous Database)
4. SQL*Plus or SQLcl for database management

### Installation Steps

```bash
# Clone Parse Server
git clone --depth 1 --branch 7.3.0 https://github.com/parse-community/parse-server.git
cd parse-server

# Clone this adapter
cd src/Adapters/Storage
git clone https://github.com/oracle-samples/oracleadapter-parse.git Oracle
cd Oracle
rm -rf .git  # CRITICAL: Parse build will fail otherwise
cd ../../../..

# Install dependencies
npm install oracledb@6.6.0
npm install --save @parse/fs-files-adapter
npm ci
```

### Database Setup (Local Docker)

```bash
# Start Oracle Free 23ai
docker run --name free23ai -d -p 1521:1521 -e ORACLE_PWD=Welcome12345 container-registry.oracle.com/database/free:latest

# Grant SODA permissions (after ~1 min startup)
sql sys/Welcome12345@localhost:1521/freepdb1 as sysdba <<EOF
alter session set container=FREEPDB1;
grant db_developer_role to pdbadmin;
grant soda_app to pdbadmin;
grant unlimited tablespace to pdbadmin;
quit;
EOF
```

### Configuration

Create `config.json` in Parse Server root:

```json
{
  "appId": "APPLICATION_ID",
  "masterKey": "MASTER_KEY",
  "allowClientClassCreation": true,
  "port": 1338,
  "filesAdapter": {
    "module": "@parse/fs-files-adapter"
  },
  "databaseAdapter": {
    "module": "./Storage/Oracle/OracleStorageAdapter",
    "options": {
      "databaseURI": "oracledb://pdbadmin:Welcome12345@localhost:1521/freepdb1",
      "collectionPrefix": ""
    }
  }
}
```

### Running

```bash
# For pre-23ai Oracle Instant Client
export ORACLEDB_VERSION=19

# Start Parse Server
ORACLE_CLIENT_LOCATION=/path/to/instantclient npm start -- ./config.json
```

For cloud Autonomous Database, also set:
```bash
ORACLE_WALLET_LOCATION=/path/to/wallet npm start -- ./config.json
```

## Testing

The adapter includes a test exclusion list (`spec/testExclusionList.json`) containing 283 Parse Server test UUIDs that are skipped due to Oracle-specific behavior differences or unsupported features.

```bash
# Run Parse Server tests with Oracle adapter
npm test
```

## Cloud Code Integration

The `cloud/` directory provides examples of Parse Cloud Functions that call Oracle PL/SQL and Advanced Queueing:

- **qapi.js**: Standalone cloud functions with embedded credentials
- **qapisrvrpool.js**: Cloud functions using Parse Server's connection pool (recommended)
- **connection.js**: Helper to access the adapter's connection pool

To use server pool in cloud code:

1. Import setter in OracleStorageAdapter.js constructor:
   ```javascript
   import { setOracleStorageAdapter } from '../../../../cloud/connection';
   setOracleStorageAdapter(this);
   ```

2. Enable events in connection pool:
   ```javascript
   await oracledb.createPool({
     // ... other config
     events: true
   });
   ```

3. Set cloud path in config.json:
   ```json
   "cloud": "./cloud/qapisrvrpool.js"
   ```

## Important Notes

### Apple Silicon

For Apple Silicon (ARM) Macs, follow `AppleARM.md` - setup differs slightly for Docker configuration.

### Database Version Compatibility

The adapter auto-detects Oracle version via `ORACLEDB_VERSION` environment variable:
- Version 23+: Uses native JSON storage type
- Version 19 and below: Uses BLOB storage type

### Known Limitations

Check `spec/testExclusionList.json` for Parse features with Oracle-specific limitations. Common differences include:
- Query operators that don't map directly to SODA QBE
- Aggregation pipeline differences
- Transaction isolation semantics

### Common Pitfalls

1. **Build failures**: Ensure `.git` directory is removed from Oracle adapter directory
2. **Connection failures**: Verify `ORACLE_CLIENT_LOCATION` points to valid Instant Client
3. **Permission errors**: Ensure database user has `SODA_APP` and `DB_DEVELOPER_ROLE` roles
4. **Cloud wallet**: For Autonomous DB, `ORACLE_WALLET_LOCATION` must point to extracted wallet directory
