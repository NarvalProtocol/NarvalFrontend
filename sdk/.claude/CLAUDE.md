# SDK Project Configuration

## Project Context
- **Type**: TypeScript SDK for blockchain integration
- **Language**: TypeScript
- **Purpose**: Client SDK for Suilend protocol interaction
- **Build System**: TypeScript compiler with custom configuration

## Key Directories
- `src/_generated/` - Auto-generated code from blockchain contracts
- `src/api/` - API layer for external interactions
- `src/lib/` - Core SDK functionality and utilities
- `src/parsers/` - Data parsing and transformation utilities
- `src/swap/` - DEX integration and swap functionality
- `src/utils/` - General utility functions

## Key Components
- `client.ts` - Main SDK client class
- `lib/transactions.ts` - Transaction building utilities
- `parsers/` - Blockchain data parsers
- `swap/` - DEX integration layer

## Development Commands
- `npm run build` - Build SDK for distribution
- `npm run typecheck` - TypeScript validation
- `npm run release` - Release management script

## Architecture Notes
- Generated types from on-chain contracts
- Client-server API integration
- Blockchain transaction utilities
- DEX swap functionality
- Type-safe blockchain interactions

## Claude Instructions
- Maintain type safety throughout SDK
- Follow existing patterns for generated code
- Ensure proper error handling for blockchain operations
- Document public API methods thoroughly
- Test SDK functionality before changes