# NewvaMind - AI-Powered Learning Platform

## Overview

NewvaMind is an AI-powered educational platform that provides personalized learning experiences through an interactive AI avatar teacher. The platform offers adaptive lessons, quizzes, and progress tracking across multiple subjects including Chemistry, Mathematics, and Coding. Built with a modern tech stack, it features a clean, approachable design inspired by EdTech leaders like Duolingo and Khan Academy, combined with contemporary SaaS aesthetics.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Build System**
- React 18+ with TypeScript for type-safe component development
- Vite as the build tool and development server for fast HMR and optimized production builds
- Wouter for lightweight client-side routing instead of React Router
- TanStack Query (React Query) for server state management with configurable caching strategies

**UI Component System**
- shadcn/ui component library built on Radix UI primitives for accessible, unstyled components
- Tailwind CSS for utility-first styling with custom design tokens
- CSS variables for theming support (light/dark mode)
- Custom design system documented in `design_guidelines.md` with specific typography scales, spacing primitives, and layout patterns

**State Management Strategy**
- React Query for all server state (user data, lessons, progress)
- React Context for global UI state (authentication, theme)
- Local component state with hooks for ephemeral UI state
- Session-based authentication state managed through custom AuthProvider

**Key Design Decisions**
- Chose shadcn/ui over pre-built component libraries for maximum customization while maintaining accessibility
- Selected Vite over Create React App for significantly faster development experience
- Implemented path aliases (@/, @shared/, @assets/) for cleaner imports across the codebase

### Backend Architecture

**Server Framework**
- Express.js with TypeScript for the HTTP server
- Session-based authentication using express-session (no JWT tokens)
- In-memory storage implementation (MemStorage class) as the primary data layer
- RESTful API design pattern for all client-server communication

**Authentication & Sessions**
- Cookie-based sessions with configurable security settings
- Session middleware configured for 7-day cookie expiration
- RequireAuth middleware for protecting authenticated routes
- User authentication state synchronized between client and server

**API Structure**
- `/api/auth/*` - Authentication endpoints (register, login, logout, me)
- `/api/subjects/*` - Subject and lesson retrieval
- `/api/progress/*` - User progress tracking and statistics
- `/api/chat/*` - AI tutor chat interactions

**Data Storage Design**
- Current: In-memory Map-based storage for development/testing
- Future-ready: Drizzle ORM configuration present for PostgreSQL migration
- Schema definitions shared between client and server via `@shared/schema`
- Data models include Users, Subjects, Lessons, Quizzes, UserProgress, and BlogPosts

**Key Design Decisions**
- Chose session-based auth over JWT for simpler implementation and built-in CSRF protection
- Used in-memory storage initially to avoid database setup complexity during early development
- Structured for easy migration to PostgreSQL via pre-configured Drizzle ORM setup

### External Dependencies

**AI Services**
- OpenAI API integration for AI tutor chat functionality
- Configured to use GPT-5 model (as specified in code comments)
- Graceful degradation when API key is not provided

**Database (Planned)**
- Neon Database (@neondatabase/serverless) - serverless PostgreSQL
- Drizzle ORM for type-safe database queries and schema management
- Migration system configured via drizzle-kit with schema in `shared/schema.ts`

**UI Component Libraries**
- Radix UI - 20+ accessible primitive components (@radix-ui/react-*)
- Recharts - Data visualization for progress tracking charts
- Embla Carousel - Touch-friendly carousel implementation
- Lucide React - Icon library for consistent iconography

**Form & Validation**
- React Hook Form for performant form state management
- Zod for runtime type validation and schema definitions
- @hookform/resolvers for integrating Zod with React Hook Form

**Development Tools**
- ESBuild for production server bundling with selective dependency bundling
- TypeScript with strict mode for type safety across the stack
- Replit-specific plugins for development experience enhancements

**Key Integration Patterns**
- Shared schema definitions (Zod) used for both validation and TypeScript types
- Environment-based configuration for production vs development behavior
- Modular asset imports with path aliases for images and generated content