# Overview

This is a YouTube clone application built with a modern full-stack architecture. The application provides video sharing functionality with features like video viewing, commenting, user profiles, and content management. It's designed as a single-page application with a React frontend and Express.js backend, using PostgreSQL for data persistence and Drizzle ORM for database operations.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript for type safety and modern component patterns
- **Routing**: Wouter for lightweight client-side routing
- **Styling**: Tailwind CSS with a comprehensive component library built on Radix UI primitives
- **State Management**: TanStack Query (React Query) for server state management and caching
- **Form Handling**: React Hook Form with Zod validation for type-safe form management
- **Build Tool**: Vite for fast development and optimized production builds

## Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules for modern JavaScript features
- **API Design**: RESTful API with endpoints for videos, users, and comments
- **Error Handling**: Centralized error middleware with structured error responses
- **Development**: Hot module replacement and development middleware integration

## Data Layer
- **Database**: PostgreSQL with Neon serverless hosting
- **ORM**: Drizzle ORM for type-safe database operations and schema management
- **Schema Design**: Relational schema with users, videos, and comments tables with proper foreign key relationships
- **Migrations**: Drizzle Kit for database schema migrations and management
- **Connection**: Connection pooling with @neondatabase/serverless for efficient database access

## Component Architecture
- **Design System**: Professional variant with consistent theming using CSS custom properties
- **Component Library**: Comprehensive UI components built on Radix UI primitives for accessibility
- **Layout**: Responsive design with collapsible sidebar navigation and grid-based video layouts
- **Video Player**: React Player integration for video playback functionality

## Development Workflow
- **Type Safety**: Shared TypeScript schemas between frontend and backend for API consistency
- **Code Quality**: Path mapping for clean imports and organized project structure
- **Hot Reloading**: Development server with automatic recompilation and browser refresh

## Key Features
- Video browsing with thumbnail grid layout
- Individual video pages with player and comments
- User-generated content with upload functionality
- Search and filtering capabilities
- Library organization with playlists and watch history
- Responsive design for mobile and desktop

# External Dependencies

## Database Services
- **Neon Database**: Serverless PostgreSQL hosting with connection pooling
- **Drizzle ORM**: Type-safe database operations and schema management

## Frontend Libraries
- **Radix UI**: Headless component primitives for accessibility and customization
- **TanStack Query**: Server state management and intelligent caching
- **React Player**: Video playback with multiple format support
- **Date-fns**: Date formatting and manipulation utilities
- **Wouter**: Lightweight routing for single-page applications

## Development Tools
- **Vite**: Build tool with hot module replacement and optimized bundling
- **TypeScript**: Static type checking and modern JavaScript features
- **Tailwind CSS**: Utility-first CSS framework with PostCSS processing
- **Replit Plugins**: Development environment integration and theme management

## Validation and Forms
- **Zod**: Runtime type validation and schema definition
- **React Hook Form**: Performant form management with minimal re-renders
- **Drizzle Zod**: Integration between database schemas and validation