# Neuroo - AI-Powered Innovation Platform

## Overview

Neuroo is a comprehensive full-stack innovation platform that connects entrepreneurs and innovators with the right collaborators through AI-powered idea analysis and matching. The platform enables users to submit ideas, receive NLP-based analysis including keyword extraction and impact scoring, discover matching collaborators, and engage in real-time collaboration through integrated chat and file sharing capabilities.

The system is designed as a hackathon-ready, production-like application with a complete tech stack including React frontend, Node.js backend, PostgreSQL database, Python NLP service, and real-time communication features.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
The client application uses React with TypeScript, built with Vite for fast development and optimized production builds. The UI is constructed using shadcn/ui components with Radix UI primitives for accessibility, styled with Tailwind CSS for responsive design. State management is handled through TanStack React Query for server state and React hooks for local state. The application uses Wouter for lightweight client-side routing.

### Backend Architecture
The server implements a dual-architecture approach with both Express.js/Node.js and TypeScript configurations. The main application server uses Express with middleware for authentication, CORS, request logging, and error handling. Database operations are managed through Drizzle ORM with PostgreSQL as the primary database. The backend includes RESTful API endpoints for user management, idea submission, collaboration features, and admin functionality.

### Database Design
The system uses PostgreSQL with Drizzle ORM for type-safe database operations. The schema includes user authentication with JWT tokens, idea storage with NLP analysis results, collaboration threads with real-time messaging capabilities, and admin metrics tracking. Database migrations are handled through Drizzle Kit.

### NLP Service Architecture
A separate Python FastAPI service handles natural language processing tasks including keyword extraction, impact scoring, category classification, and vector embedding generation. The service uses spaCy for text processing and sentence-transformers for semantic embeddings. A fallback simple-nlp implementation provides demo functionality when full NLP models are unavailable.

### Real-time Communication
Socket.IO integration enables real-time collaboration features including instant messaging, live updates, and notification systems. The WebSocket connection supports thread-based conversations and file sharing capabilities.

### Authentication & Security
JWT-based authentication system with bcrypt password hashing. The middleware stack includes token validation, user session management, and role-based access control for different user types (founders, mentors, investors, citizens).

### File Management
Cloudinary integration for media storage and processing, supporting various file types including images, videos, audio, and documents. Multer middleware handles multipart file uploads with size and type restrictions.

## External Dependencies

### Database Services
- **PostgreSQL**: Primary database using Neon serverless PostgreSQL with connection pooling
- **Drizzle ORM**: Type-safe database operations with schema management and migrations

### Cloud Services
- **Cloudinary**: Media storage and processing for user-generated content including images, videos, and documents

### AI/ML Services
- **spaCy**: Natural language processing for keyword extraction and entity recognition
- **Sentence Transformers**: Vector embeddings for semantic similarity matching between ideas and users

### Development Tools
- **Vite**: Frontend build tool with hot module replacement and optimized production builds
- **TanStack React Query**: Server state management and caching
- **Socket.IO**: Real-time bidirectional communication for live collaboration features
- **shadcn/ui**: Component library built on Radix UI primitives for accessible, customizable UI components

### Authentication & Security
- **bcryptjs**: Password hashing and verification
- **jsonwebtoken**: JWT token generation and validation for secure API access
- **CORS**: Cross-origin resource sharing configuration for API security