# AGENTS.md

This file provides guidance to coding agents when working with code in this repository.

## Repository Overview

This repository implements a **full-featured MCP Server** (Model Context Protocol Server) that exposes [usql](https://github.com/xo/usql) capabilities to AI assistants and LLM applications. The server enables AI models to execute SQL queries and inspect database schemas across any database system supported by usql, with enterprise-ready features including background execution, progress tracking, query safety validation, schema resources, SQL workflow prompts, and performance optimizations.

**Key Responsibilities**:
- Safely bridge user queries to usql CLI execution
- Handle connection strings with credential sanitization
- Parse and validate results with safety analysis
- Manage long-running queries with background execution
- Provide schema browsing via MCP resources
- Offer SQL workflow templates via MCP prompts
- Track progress for long operations
- Cache schema data for performance
- Rate limit requests for security

## Development Language & Stack

The project is implemented in **TypeScript/Node.js** with the following core dependencies:

- **@modelcontextprotocol/sdk**: Official SDK for building MCP servers (v1.x)
- **usql**: Invoked as an external CLI process (must be installed system-wide)
- **node-sql-parser**: For query validation and safety analysis
- Other standard Node.js utilities for process execution and error handling

## MCP Capabilities Implemented

This server implements all 4 MCP capabilities:

1. **Tools** (8 tools): SQL execution, schema inspection, job management
2. **Resources**: Browse database metadata via `sql://` URIs with templates
3. **Prompts**: 6 SQL workflow templates for common tasks
4. **Progress**: Real-time progress notifications for long operations

All capabilities declare `listChanged: true` for protocol compliance.

## Architecture

Read `docs/ARCHITECTURE.md` before you change execution, tools, resources, prompts, safety analysis, caching, rate limiting, configuration, or error handling. It holds the project layout, design patterns, implementation notes, debug namespaces, and configuration order.

## Essential Commands (follow this workflow strictly)

### Development Workflow

> Always execute these steps in order when making changes. Do not skip lint/type-check/test/build before finishing.

```bash
# 1) Install dependencies (includes MCP SDK)
npm install

# 2) TypeScript compilation (required before running server)
npm run build

# 3) Run compiled server (outputs to stdio for MCP protocol)
node dist/index.js

# 4) Development mode with auto-rebuild (use while iterating)
npm run dev

# 5) Run test suite (mandatory): unit + integration tests
npm test

# 6) Type checking (mandatory)
npm run type-check

# 7) Linting (mandatory)
npm run lint

# 8) Format code (mandatory before finalizing changes)
npm run format
```

### Testing Strategy

- **Unit Tests**: Mock usql subprocess output, test tool parameter validation, test output parsing
- **Integration Tests**: Require actual usql CLI + test databases (SQLite for portability)
- **Test Database Setup**: Include minimal test fixtures (SQLite .db file or schema init script)

```bash
# Run all tests
npm test

# Run specific test file
npm test -- execute-query.test.ts

# Run with coverage
npm test -- --coverage

# Integration tests (require usql installed)
npm test -- integration

# Watch mode during development
npm test -- --watch
```

## Testing Databases

For integration tests, use **SQLite** (no external server needed):

```bash
# Create test database
sqlite3 test.db < schema.sql

# In tests, use connection string
const connStr = `sqlite:///${process.cwd()}/tests/fixtures/test.db`;
```

**Test fixtures** in `tests/fixtures/`:
- `test.db` - SQLite database with sample data
- `schema.sql` - Schema initialization script

## Security Checklist

When implementing a new tool or feature:

- [ ] Validate connection string format
- [ ] Sanitize error messages before returning to client (no credentials)
- [ ] Set query timeout to prevent resource exhaustion
- [ ] Log queries without credentials (for debugging)
- [ ] Analyze query safety (if executing SQL)
- [ ] Support AbortSignal for cancellation
- [ ] Hash connection strings (don't store full strings)
- [ ] Document security implications
- [ ] Test with malicious inputs
- [ ] Verify rate limiting applies

**Additional safety measures**:
- Never use `eval()` or `Function()` constructors
- Validate all user inputs against JSON schemas
- Use prepared statements when possible (not applicable with usql)
- Limit result sizes (default: 10MB)
- Block dangerous operations if configured
- Require WHERE clauses if configured

## Dependencies to Avoid

- **Database drivers** (libpq, mysql, oracledb, etc.): usql handles this via subprocess
- **Heavy ORMs** (TypeORM, Sequelize, Prisma): usql is the abstraction layer
- **Global mutable state**: Keep tool handlers pure/stateless for MCP protocol
- **Synchronous I/O**: All operations should be async
- **Undocumented npm packages**: Stick to well-maintained dependencies

## Testing Best Practices

1. **Unit tests should not require usql**: Mock subprocess execution
2. **Integration tests should use SQLite**: Portable, no server needed
3. **Test fixtures should be minimal**: Small datasets, clear purpose
4. **Clean up after tests**: Reset config cache, clear job manager
5. **Test error paths**: Invalid inputs, timeouts, cancellation
6. **Test concurrent execution**: Multiple requests, background jobs
7. **Test safety analysis**: All risk levels, blocking policies

**Coverage target**: >80% for all modules

## Common Pitfalls

1. **Forgetting to sanitize credentials**: Always use `sanitizeConnectionString()`
2. **Not handling AbortSignal**: All async operations should support cancellation
3. **Hardcoding database-specific syntax**: Use `database-mapper.ts`
4. **Not cleaning up subprocesses**: Always kill on timeout/abort
5. **Exposing internal errors**: Format all errors through `formatMcpError()`
6. **Skipping safety analysis**: Always analyze queries before execution
7. **Forgetting to track elapsed time**: All responses should include `elapsed_ms`
8. **Not testing with real usql**: Integration tests catch subprocess issues
