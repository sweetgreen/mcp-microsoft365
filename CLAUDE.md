# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Microsoft 365 Core MCP Server - A Model Context Protocol (MCP) server that provides comprehensive tools for managing Microsoft 365 services via the Microsoft Graph API. Supports both stdio and HTTP transports, with Smithery deployment integration.

## Common Commands

```bash
# Build
npm run build              # TypeScript compilation to build/

# Development
npm run dev                # Run with ts-node (stdio mode)
npm run dev:http           # Run with HTTP transport
npm run dev:stateless      # HTTP mode without session management
npm run dev:smithery       # Smithery local development

# Production
npm start                  # Run compiled (stdio mode)
npm run start:http         # Run compiled with HTTP transport

# Linting
npm run lint               # ESLint on src/**/*.ts

# Smithery deployment
npm run build:smithery     # Build for Smithery
npx smithery dev           # Local Smithery testing
```

## Architecture

### Entry Points

- **`src/index.ts`** - Application entry point, handles transport selection (stdio vs HTTP) and Express server setup for HTTP mode. Configures OAuth endpoints, CORS, and session management.
- **`src/server.ts`** - `M365CoreServer` class that initializes the MCP server, registers all tools/resources/prompts, and manages Graph API authentication.
- **`smithery.ts`** - Smithery SDK entry point with config schema for deployment.

### Core Patterns

**Lazy Authentication**: Graph API credentials are validated only when tools are executed, not at startup. This allows server discovery without credentials:
```typescript
// In each tool handler
this.validateCredentials();  // Checks env vars, throws if missing
this.getGraphClient();       // Lazy-initializes Graph client
```

**Token Caching**: Tokens are cached by scope in `this.tokenCache` with automatic refresh when expired.

### Directory Structure

```
src/
├── handlers/           # Tool handlers by domain (intune, compliance, dlp, etc.)
├── schemas/            # Zod schemas for identity security, policies, documents
├── types/              # TypeScript interfaces and type declarations
├── utils/              # Graph client utilities, dynamic tool generation
├── auth/               # OAuth provider and middleware
├── tool-definitions.ts # Zod schemas for all MCP tools
├── tool-metadata.ts    # Tool descriptions and MCP annotations
├── resources.ts        # MCP resource definitions
└── prompts.ts          # MCP prompt definitions
```

### Handler Organization

Handlers are grouped by Microsoft 365 domain:
- **`handlers/intune-*.ts`** - Intune device management (macOS, Windows)
- **`handlers/compliance-handler.ts`** - Compliance frameworks (HIPAA, SOC2, ISO27001, CIS)
- **`handlers/dlp-handler.ts`** - Data Loss Prevention policies
- **`handlers/identity-security-handler.ts`** - Named locations, authentication strengths, identity protection
- **`handlers/security-policy-handlers.ts`** - Defender, Teams, Exchange, SharePoint policies
- **`handlers/*-document-handler.ts`** - PowerPoint, Word, HTML report generation

### Transport Modes

Set via environment variables:
- **stdio** (default): Standard MCP transport for CLI integration
- **HTTP stateful** (`USE_HTTP=true`): Session-managed HTTP with `/mcp` endpoint
- **HTTP stateless** (`USE_HTTP=true STATELESS=true`): New server instance per request

### Required Graph API Permissions

Core permissions needed in Azure AD app registration:
- `Directory.ReadWrite.All`, `Group.ReadWrite.All`, `User.ReadWrite.All`
- `DeviceManagementConfiguration.ReadWrite.All`, `DeviceManagementManagedDevices.ReadWrite.All`
- `SecurityEvents.ReadWrite.All`, `AuditLog.Read.All`
- `Policy.ReadWrite.ConditionalAccess`, `RoleManagement.ReadWrite.Directory`

See README.md for complete permission list.

## Environment Variables

```bash
# Required
MS_TENANT_ID=your-tenant-id
MS_CLIENT_ID=your-client-id
MS_CLIENT_SECRET=your-client-secret

# Optional
PORT=8080                    # Default: 8080
LOG_LEVEL=info               # debug, info, warn, error
USE_HTTP=true                # Enable HTTP transport
STATELESS=true               # Stateless HTTP mode
MS_REDIRECT_URI=http://...   # OAuth redirect URI
```

## Key Dependencies

- `@modelcontextprotocol/sdk` - MCP protocol implementation
- `@microsoft/microsoft-graph-client` - Microsoft Graph API client
- `@azure/msal-node` - Azure AD authentication
- `zod` v4 - Schema validation (required by Smithery SDK 3.x)
- `@smithery/sdk` - Smithery deployment integration

## TypeScript Configuration

- Target: ES2020 with ES modules
- Output: `build/` directory
- Excluded from build: `smithery.ts`, backup files, broken definitions
