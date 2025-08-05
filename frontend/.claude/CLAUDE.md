# Frontend Project Configuration

## Project Context
- **Type**: Next.js frontend application
- **Language**: TypeScript/React
- **Build System**: Next.js with custom configuration
- **Testing**: Component testing and E2E testing
- **Deployment**: Production-ready with Sentry integration

## Key Directories
- `src/components/` - React components organized by domain
- `src/pages/` - Next.js pages and API routes
- `src/lib/` - Utility functions and business logic
- `src/contexts/` - React context providers
- `src/hooks/` - Custom React hooks

## Development Commands
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run typecheck` - TypeScript validation
- `npm run lint` - ESLint validation

## Architecture Notes
- Component-based architecture with domain separation
- TypeScript for type safety
- Sentry integration for error monitoring
- Tailwind CSS for styling
- Next.js for SSR and routing

## Claude Instructions
- Follow existing TypeScript patterns
- Use component composition over inheritance
- Maintain consistent file organization
- Ensure accessibility compliance
- Test components thoroughly before completion