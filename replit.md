# Resume Builder Application

## Overview

This is a full-stack resume builder application built with React and Express. The application allows users to create, edit, and preview professional resumes with multiple template options. It features a modern, responsive design using shadcn/ui components and Tailwind CSS for styling.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Build Tool**: React 18 with Vite as the build system for fast development and optimized production builds.

**UI Component System**: Uses shadcn/ui component library built on top of Radix UI primitives, providing accessible and customizable components. The design system follows a "new-york" style variant with neutral base colors and CSS variables for theming.

**State Management**: Local state management using React hooks with a custom `useResumeData` hook that handles all resume data operations including CRUD operations for personal info, education, experience, skills, and projects.

**Routing**: Client-side routing implemented with Wouter for lightweight navigation.

**Styling**: Tailwind CSS with custom design tokens and CSS variables for consistent theming. Supports both light and dark modes through CSS custom properties.

**Data Fetching**: TanStack Query (React Query) for server state management with custom query functions for API communication.

### Backend Architecture

**Framework**: Express.js server with TypeScript support for type safety.

**Development Setup**: Uses tsx for development with hot reloading and esbuild for production builds.

**Storage Layer**: Implements a storage interface pattern with an in-memory storage implementation. The architecture supports easy swapping to database-backed storage through the IStorage interface.

**API Design**: RESTful API structure with `/api` prefix for all backend routes. Includes request logging middleware for debugging and monitoring.

**Error Handling**: Centralized error handling middleware that normalizes error responses.

### Database Schema

**ORM**: Drizzle ORM configured for PostgreSQL with Neon Database as the serverless database provider.

**Schema Management**: Database schema defined in TypeScript with Zod validation schemas for type-safe data operations.

**User Model**: Simple user table with id, username, and password fields. Uses UUID as primary key with PostgreSQL's `gen_random_uuid()` function.

**Migrations**: Database migrations managed through drizzle-kit with migrations stored in the `/migrations` directory.

### Build & Development

**Development Environment**: Vite dev server with HMR, custom error overlay, and Replit-specific plugins for enhanced development experience.

**Production Build**: Two-stage build process - frontend assets built with Vite, backend compiled with esbuild targeting Node.js ESM format.

**Path Aliases**: Configured path mapping for clean imports using `@/` for client components and `@shared/` for shared utilities.

## External Dependencies

### Core Framework Dependencies
- **React 18**: Frontend framework with modern hooks and concurrent features
- **Express.js**: Backend web framework for Node.js
- **Vite**: Fast build tool and development server
- **TypeScript**: Type safety across the entire application

### UI & Styling
- **shadcn/ui**: Component library built on Radix UI primitives
- **Tailwind CSS**: Utility-first CSS framework
- **Radix UI**: Accessible component primitives for complex UI elements
- **Lucide React**: Icon library for consistent iconography
- **class-variance-authority**: Utility for creating component variants

### Database & ORM
- **Drizzle ORM**: Type-safe database toolkit
- **Neon Database**: Serverless PostgreSQL database
- **drizzle-zod**: Integration between Drizzle and Zod for schema validation

### Data Management
- **TanStack Query**: Server state management and caching
- **React Hook Form**: Form handling with validation
- **Zod**: Schema validation library

### Development Tools
- **Replit Plugins**: Development banner, cartographer, and error modal for enhanced Replit experience
- **PostCSS**: CSS processing with Tailwind CSS integration
- **ESBuild**: Fast JavaScript bundler for production builds

### Routing & Navigation
- **Wouter**: Lightweight client-side routing library

The application is designed to be easily deployable on Replit with all necessary configuration files and can be extended to support additional resume templates, user authentication, and cloud storage integration.