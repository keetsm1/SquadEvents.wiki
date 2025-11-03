#  Architecture Overview

This application is a modern event management platform built with a **React frontend** and **Supabase backend**. The architecture is designed to be **modular, scalable, and secure**, supporting features such as:

- User authentication and role-based access  
- Event creation, management, and RSVPs  
- Social interactions (friends, notifications)  
- Ticketing with QR codes  
- Real-time updates and event discovery  

The system is divided into **three main layers**:

1. **Frontend (Client Layer)**  
   Handles UI rendering, user interactions, form validation, and state management.

2. **API / Service Layer**  
   Handles business logic, communication with the database, and real-time updates.

3. **Backend (Database & Services)**  
   Stores persistent data, manages authentication, authorization, and file storage.

---
# Component Descriptions

## Frontend
- **React + TypeScript:** Strongly-typed UI components and pages.  
- **Tailwind + Shadcn UI:** Consistent styling with reusable components.  
- **React Hook Form + Zod:** Form management with validation schemas.  
- **Context API:** Global state management across the application.  

## API / Service Layer
- **Supabase Client:** Handles database queries, mutations, and real-time subscriptions.  
- **Custom Services:** Encapsulate business logic for events, RSVPs, tickets, and social features.  

## Backend
- **Supabase (PostgreSQL):** Stores structured data for users, events, tickets, friends, companies, notifications, and saved events.  
- **Authentication:** Supabase Auth with email/password and social logins.  
- **File Storage:** Secure storage for event images and user avatars.  

## Security
- **RLS Policies:** Enforce row-level access control for multi-tenant safety.  
- **JWT Tokens:** Secure session and authorization management.  
- **Input Validation:** Zod ensures safe and consistent data from frontend to backend.  

## Build & Deployment
- **Vite:** Fast development server and optimized production builds.  
- **CI/CD Pipeline:** Ready for automated deployment.  
- **Static Hosting:** Efficient delivery of frontend assets.  

## Testing & Performance
- **Testing:** Unit, integration, and end-to-end tests ensure application reliability.  
- **Performance:** Code splitting, lazy loading, memoization, and image optimization for fast load times.

---

#  Architecture Diagram

```mermaid
graph LR
A["Frontend: React + TypeScript + Tailwind + Shadcn UI"] --> B["API Layer: Supabase Client + Custom Services"]
B --> C["Backend: Supabase - PostgreSQL"]
C --> D["Authentication: Supabase Auth"]
B --> E["File Storage: Event Images, User Avatars"]
A --> F["State Management: React Context API + React Hook Form"]
A --> G["Validation: Zod"]
A --> H["Routing & Pages"]
A --> I["Reusable UI Components"]
C --> J["Database Tables: profiles, events, rsvps, tickets, friends, companies, notifications, saved_events"]
C --> K["Security: RLS, JWT, Zod Validation"]
A --> L["Build Tool: Vite"]
L --> M["Deployment: CI/CD + Static Hosting"]
A --> N["Testing: Unit + Integration + E2E"]
A --> O["Performance: Lazy Loading + Code Splitting + Memoization"]




