# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Build Commands
- `bun dev` - Start Next.js development server (run from `frontend/`)
- `bun build` - Build Next.js production bundle (run from `frontend/`)
- `bun start` - Start Next.js production server (run from `frontend/`)

### Code Quality
- `bun lint` - Run complete linting pipeline: ESLint + Prettier + TypeScript check (run from `frontend/`, `sdk/`, or `scripts/`)
- `bun eslint` - Run ESLint with auto-fix (run from `frontend/`, `sdk/`, or `scripts/`)
- `bun prettier` - Format code with Prettier (run from `frontend/`, `sdk/`, or `scripts/`)
- `bun tsc --noEmit` - TypeScript type checking without emitting files

### SDK Development
- `bun run build` - Build SDK TypeScript to JavaScript (run from `sdk/`)
- `bun run release` - Build and publish SDK to NPM (run from `sdk/`)

### Scripts Execution
- `bun run src/[script].ts` - Execute utility scripts (run from `scripts/`)

## Project Architecture

### Monorepo Structure
This is a TypeScript monorepo with three main packages:
- **frontend/**: Next.js 15 application (main DeFi interface)
- **sdk/**: TypeScript SDK for Suilend protocol interactions
- **scripts/**: Administrative and utility scripts

### Key Technologies
- **Next.js 15** with React 18 for the frontend
- **Sui blockchain** integration via @mysten/sui and related packages
- **Radix UI** components for the design system
- **Tailwind CSS** for styling with SCSS modules for complex components
- **SWR** for data fetching and caching
- **LaunchDarkly** for feature flags
- **Sentry** for error tracking and monitoring

### Frontend Architecture

**Context System**: The app uses a multi-layered context architecture:
- `AppContext` - Central app state (lending markets, reserves, rewards)
- `UserContext` - User-specific data and wallet state
- `DashboardContext` - Dashboard-specific state
- Specialized contexts for `SendContext`, `SwapContext`, `LeaderboardContext`

**Component Organization**:
- `components/shared/` - Reusable UI components
- `components/ui/` - Base UI components (shadcn/ui style)
- `components/dashboard/` - Dashboard-specific components
- `components/admin/` - Admin panel components
- `components/layout/` - Layout and navigation components

**Data Fetching Pattern**: Uses SWR with custom fetchers in `fetchers/` directory for efficient data management and caching.

**State Management**: Context-based state management with custom hooks, no external state library.

### SDK Architecture

**Core Client**: `SuilendClient` class handles all protocol interactions:
- Lending market operations (deposit, withdraw, borrow, repay)
- Obligation management
- Reward claiming and distribution
- Price feed updates via Pyth network
- Rate limiting and admin functions

**Generated Code**: `_generated/` contains auto-generated Sui Move bindings and type definitions.

**Integration Patterns**: Built for integration with DeFi protocols including:
- Cetus DEX for swaps
- Pyth Network for price feeds
- Wormhole for cross-chain operations

### Key Integrations

**Sui Blockchain**: Deep integration with Sui's Move-based smart contracts via generated bindings.

**Price Feeds**: Pyth Network integration for real-time price data with automatic staleness detection and updates.

**Wallet Integration**: Multiple wallet support via @mysten/dapp-kit with custom wallet adapters.

**Third-Party DeFi**: Integrations with major Sui DeFi protocols like Cetus, FlowX, and 7K Protocol.

## Environment Configuration

### Required Environment Variables
- `NEXT_PUBLIC_SUILEND_USE_BETA_MARKET` - Toggle between beta and production markets
- Sentry configuration for error tracking
- LaunchDarkly SDK keys for feature flags

### Network Configuration
The app supports multiple Sui networks with different lending market configurations:
- Production markets on Sui mainnet
- Beta markets for testing new features

## Development Patterns

### Component Development
- Use TypeScript strictly - no JS files in main codebase
- Follow the established component patterns in `components/shared/`
- Leverage the design system via Radix UI components
- Use Tailwind classes with occasional SCSS modules for complex styling

### Data Flow
- Use SWR for server state with custom fetchers
- Context providers for client state management
- Custom hooks for complex state logic

### Error Handling
- Sentry integration for production error tracking
- Comprehensive error boundaries throughout the app
- User-friendly error messages via toast notifications

### Code Quality
- ESLint + Prettier enforced via pre-commit hooks
- TypeScript strict mode enabled
- Comprehensive type safety throughout the codebase

## Testing Strategy

The project uses Playwright for end-to-end testing patterns, though test files are not extensively present in the current codebase. When adding tests:
- Use Playwright for user journey testing
- Test critical DeFi operations (deposit, withdraw, borrow, repay)
- Validate wallet connection and transaction flows