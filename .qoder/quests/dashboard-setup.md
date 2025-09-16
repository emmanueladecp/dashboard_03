# Inventory Dashboard Design

## Overview

The Inventory Dashboard is a modern web application designed to monitor stock quantities for raw materials and finished goods. Built with a mobile-first approach, it provides real-time inventory visibility with role-based access control for different organizational levels.

### Key Features
- Real-time stock quantity monitoring
- Role-based access control (Superadmin, Area Sales Manager, Area Sales Supervisor)
- User management with area mapping
- Authentication and profile management
- Responsive design with mobile-first approach
- Raw materials and finished goods tracking

## Technology Stack & Dependencies

### Frontend
- **Framework**: Next.js 14 (App Router)
- **UI Framework**: shadcn/ui with Tailwind CSS
- **Language**: TypeScript
- **Styling**: Tailwind CSS with responsive design utilities

### Backend & Services
- **Database**: Supabase (PostgreSQL)
- **Authentication**: Clerk
- **API**: Next.js API Routes with TypeScript

### Key Dependencies
```json
{
  "@clerk/nextjs": "latest",
  "@supabase/supabase-js": "latest",
  "shadcn/ui": "latest",
  "tailwindcss": "latest"
}
```

## Architecture

### System Architecture
```mermaid
graph TB
    A[Client Browser] --> B[Next.js App Router]
    B --> C[Clerk Authentication]
    B --> D[Supabase Database]
    B --> E[shadcn/ui Components]
    
    C --> F[User Session Management]
    D --> G[Inventory Data]
    D --> H[User Profiles]
    D --> I[Area Management]
    
    subgraph "Database Tables"
        G --> G1[Raw Materials]
        G --> G2[Finished Goods]
        H --> H1[User Profiles]
        I --> I1[Master Areas]
    end
```

### Component Architecture

#### Layout Structure
```mermaid
graph TD
    A[Root Layout] --> B[Header]
    A --> C[Sidebar]
    A --> D[Main Content]
    A --> E[Footer]
    
    B --> B1[App Name/Logo]
    B --> B2[User Menu]
    B --> B3[Notifications]
    
    C --> C1[Navigation Menu]
    C --> C2[Quick Actions]
    
    D --> D1[Dashboard View]
    D --> D2[Inventory Lists]
    D --> D3[User Management]
    D --> D4[Area Management]
```

#### Component Hierarchy
```
app/
├── layout.tsx (ClerkProvider wrapper)
├── page.tsx (Dashboard main)
├── components/
│   ├── ui/ (shadcn/ui components)
│   ├── layout/
│   │   ├── Header.tsx
│   │   ├── Sidebar.tsx
│   │   └── Footer.tsx
│   ├── dashboard/
│   │   ├── InventoryOverview.tsx
│   │   ├── StockCards.tsx
│   │   └── InventoryTable.tsx
│   ├── auth/
│   │   ├── SignInForm.tsx
│   │   └── ProfileSettings.tsx
│   └── admin/
│       ├── UserManagement.tsx
│       └── AreaManagement.tsx
├── dashboard/
│   └── page.tsx
├── inventory/
│   ├── raw-materials/
│   │   └── page.tsx
│   └── finished-goods/
│       └── page.tsx
├── admin/
│   ├── users/
│   │   └── page.tsx
│   └── areas/
│       └── page.tsx
└── api/
    ├── inventory/
    ├── users/
    └── areas/
```

## Authentication & Authorization

### Clerk Integration Architecture
```mermaid
sequenceDiagram
    participant U as User
    participant C as Clerk
    participant A as Next.js App
    participant S as Supabase
    
    U->>C: Sign Up/Sign In
    C->>A: Authentication Token
    A->>S: Store User Profile with Clerk ID
    S->>A: User Data with Role
    A->>U: Authorized Dashboard Access
```

### Role-Based Access Control
| Role | Permissions |
|------|-------------|
| **Superadmin** | • Manage all users<br>• Manage areas<br>• Map users to areas<br>• Full inventory access |
| **Area Sales Manager** | • View assigned area inventory<br>• Manage area team<br>• Update profile |
| **Area Sales Supervisor** | • View assigned area inventory<br>• Update profile |

### Authentication Flow
1. **Sign Up Process**
   - User registers via Clerk
   - Clerk user ID stored in Supabase user_profiles table
   - Default role assignment
   - Profile completion

2. **Sign In Process**
   - Clerk authentication
   - Role retrieval from Supabase
   - Dashboard access based on permissions

3. **Profile Management**
   - View/update profile information
   - Password reset via Clerk
   - Role-based UI rendering

## Data Models & Database Schema

### Supabase Database Structure

#### User Profiles Table
```sql
CREATE TABLE user_profiles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    clerk_user_id VARCHAR NOT NULL UNIQUE,
    email VARCHAR NOT NULL,
    full_name VARCHAR,
    role VARCHAR CHECK (role IN ('superadmin', 'area sales manager', 'area sales supervisor')),
    area_id INTEGER REFERENCES master_areas(id),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

#### Master Areas Table
```sql
CREATE TABLE master_areas (
    id SERIAL PRIMARY KEY,
    name VARCHAR NOT NULL,
    erp_id INTEGER NOT NULL UNIQUE,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

#### Raw Materials Table
```sql
CREATE TABLE raw_materials (
    id SERIAL PRIMARY KEY,
    name VARCHAR NOT NULL,
    erp_id INTEGER NOT NULL UNIQUE,
    current_stock INTEGER DEFAULT 0,
    unit VARCHAR DEFAULT 'pieces',
    area_id INTEGER REFERENCES master_areas(id),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

#### Finished Goods Table
```sql
CREATE TABLE finished_goods (
    id SERIAL PRIMARY KEY,
    name VARCHAR NOT NULL,
    erp_id INTEGER NOT NULL UNIQUE,
    current_stock INTEGER DEFAULT 0,
    unit VARCHAR DEFAULT 'pieces',
    area_id INTEGER REFERENCES master_areas(id),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

### Entity Relationships
```mermaid
erDiagram
    USER_PROFILES ||--o{ MASTER_AREAS : "assigned to"
    MASTER_AREAS ||--o{ RAW_MATERIALS : "contains"
    MASTER_AREAS ||--o{ FINISHED_GOODS : "contains"
    
    USER_PROFILES {
        uuid id PK
        varchar clerk_user_id UK
        varchar email
        varchar full_name
        varchar role
        integer area_id FK
        timestamp created_at
        timestamp updated_at
    }
    
    MASTER_AREAS {
        serial id PK
        varchar name
        integer erp_id UK
        timestamp created_at
        timestamp updated_at
    }
    
    RAW_MATERIALS {
        serial id PK
        varchar name
        integer erp_id UK
        integer current_stock
        varchar unit
        integer area_id FK
        timestamp created_at
        timestamp updated_at
    }
    
    FINISHED_GOODS {
        serial id PK
        varchar name
        integer erp_id UK
        integer current_stock
        varchar unit
        integer area_id FK
        timestamp created_at
        timestamp updated_at
    }
```

## API Endpoints Reference

### Authentication Endpoints
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/auth/sync-user` | Sync Clerk user to Supabase | Yes |
| GET | `/api/auth/profile` | Get user profile | Yes |
| PUT | `/api/auth/profile` | Update user profile | Yes |

### Inventory Endpoints
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/inventory/raw-materials` | Get raw materials list | Yes |
| GET | `/api/inventory/finished-goods` | Get finished goods list | Yes |
| GET | `/api/inventory/overview` | Get inventory overview | Yes |

### Admin Endpoints (Superadmin only)
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/admin/users` | Get all users | Superadmin |
| PUT | `/api/admin/users/:id` | Update user role/area | Superadmin |
| GET | `/api/admin/areas` | Get all areas | Superadmin |
| POST | `/api/admin/areas` | Create new area | Superadmin |
| PUT | `/api/admin/areas/:id` | Update area | Superadmin |

### Request/Response Schema

#### User Profile Response
```typescript
interface UserProfile {
  id: string;
  clerkUserId: string;
  email: string;
  fullName?: string;
  role: 'superadmin' | 'area sales manager' | 'area sales supervisor';
  areaId?: number;
  area?: {
    id: number;
    name: string;
    erpId: number;
  };
}
```

#### Inventory Item Response
```typescript
interface InventoryItem {
  id: number;
  name: string;
  erpId: number;
  currentStock: number;
  unit: string;
  areaId: number;
  area: {
    name: string;
    erpId: number;
  };
}
```

## Business Logic Layer

### Inventory Management Features

#### Stock Monitoring System
```mermaid
flowchart TD
    A[User Accesses Dashboard] --> B{Check User Role}
    B -->|Superadmin| C[Show All Areas Inventory]
    B -->|Area Manager/Supervisor| D[Show Assigned Area Only]
    
    C --> E[Display Raw Materials]
    C --> F[Display Finished Goods]
    D --> E
    D --> F
    
    E --> G[Real-time Stock Numbers]
    F --> G
    G --> H[Stock Level Indicators]
    H --> I[Low Stock Alerts]
```

#### User Management Workflow (Superadmin)
```mermaid
flowchart TD
    A[Superadmin Login] --> B[Access User Management]
    B --> C[View All Users List]
    C --> D{Action Required?}
    
    D -->|Assign Area| E[Select User]
    E --> F[Choose Area from Dropdown]
    F --> G[Update User-Area Mapping]
    
    D -->|Change Role| H[Select User]
    H --> I[Update Role]
    I --> J[Apply Permission Changes]
    
    G --> K[Success Notification]
    J --> K
```

### Area Management Features

#### Area Creation & Management
```mermaid
flowchart TD
    A[Superadmin Creates Area] --> B[Enter Area Name]
    B --> C[Enter ERP ID]
    C --> D[Validate Unique ERP ID]
    D -->|Valid| E[Save to Database]
    D -->|Duplicate| F[Show Error Message]
    E --> G[Area Available for User Assignment]
```

## Styling Strategy

### Tailwind CSS Configuration
- **Mobile-First Approach**: All components designed for mobile screens first
- **Responsive Breakpoints**: 
  - `sm`: 640px (tablets)
  - `md`: 768px (small laptops)
  - `lg`: 1024px (desktops)
  - `xl`: 1280px (large screens)

### shadcn/ui Component Usage
| Component | Purpose | Responsive Features |
|-----------|---------|-------------------|
| `Card` | Inventory item containers | Stacked on mobile, grid on desktop |
| `Table` | Data display | Horizontal scroll on mobile |
| `Dialog` | User/Area management forms | Full-screen on mobile |
| `Sheet` | Mobile navigation sidebar | Slide-in navigation |
| `Button` | Actions | Touch-friendly sizing |

### Design System
```mermaid
graph LR
    A[Design Tokens] --> B[Colors]
    A --> C[Typography]
    A --> D[Spacing]
    A --> E[Shadows]
    
    B --> B1[Primary: Blue]
    B --> B2[Success: Green]
    B --> B3[Warning: Yellow]
    B --> B4[Error: Red]
    
    C --> C1[Headings: font-bold]
    C --> C2[Body: font-normal]
    C --> C3[Small: text-sm]
    
    D --> D1[Base Unit: 4px]
    D --> D2[Component Gaps: 16px]
    D --> D3[Section Gaps: 32px]
```

## State Management

### Client-Side State Management
```mermaid
graph TD
    A[React Context] --> B[User Session State]
    A --> C[Inventory Data State]
    A --> D[UI State]
    
    B --> B1[Current User Profile]
    B --> B2[User Permissions]
    B --> B3[Area Assignment]
    
    C --> C1[Raw Materials List]
    C --> C2[Finished Goods List]
    C --> C3[Stock Levels]
    
    D --> D1[Sidebar Visibility]
    D --> D2[Modal States]
    D --> D3[Loading States]
```

### State Management Strategy
- **Clerk Session**: User authentication state
- **React Context**: Application-wide state for user profile and permissions
- **SWR/React Query**: Server state management for inventory data
- **Local State**: Component-specific UI states

## API Integration Layer

### Supabase Client Configuration
```typescript
// lib/supabase.ts
interface SupabaseConfig {
  url: string;
  anonKey: string;
  serviceRoleKey?: string; // Server-side only
}

// Client-side usage
const supabaseClient = createClientSupabaseClient();

// Server-side usage with RLS bypass
const supabaseAdmin = createServerSupabaseClient();
```

### Data Fetching Patterns
```mermaid
sequenceDiagram
    participant C as Component
    participant H as Custom Hook
    participant A as API Route
    participant S as Supabase
    
    C->>H: useInventoryData()
    H->>A: GET /api/inventory
    A->>S: Query with RLS
    S->>A: Filtered Data
    A->>H: JSON Response
    H->>C: Cached Data
```

### Custom Hooks for Data Management
- `useUserProfile()`: Manages user profile data
- `useInventoryData()`: Fetches inventory based on user permissions
- `useAreaManagement()`: Handles area CRUD operations (Superadmin only)
- `useUserManagement()`: Handles user management (Superadmin only)

## Testing Strategy

### Unit Testing
- **Framework**: Jest with React Testing Library
- **Components**: All UI components with user interactions
- **Hooks**: Custom hooks for data fetching and state management
- **Utilities**: Helper functions and API utilities

### Integration Testing
- **API Routes**: Test all endpoints with different user roles
- **Authentication Flow**: Clerk integration testing
- **Database Operations**: Supabase integration testing

### End-to-End Testing
- **Framework**: Playwright
- **User Flows**:
  - Complete authentication flow
  - Inventory viewing based on roles
  - User management (Superadmin)
  - Area management (Superadmin)
  - Profile management

### Testing Scenarios by Role
| Test Scenario | Superadmin | Area Manager | Area Supervisor |
|---------------|------------|--------------|-----------------|
| View all inventory | ✅ | ❌ | ❌ |
| View assigned area inventory | ✅ | ✅ | ✅ |
| Manage users | ✅ | ❌ | ❌ |
| Manage areas | ✅ | ❌ | ❌ |
| Update profile | ✅ | ✅ | ✅ |

## Implementation Guide

### Step-by-Step Setup Instructions

#### Step 1: Project Initialization

**Create project subfolder and initialize Next.js:**
```bash
# Navigate to your project directory
cd d:\code\qoder\dashboard_03

# Create project subfolder
mkdir project
cd project

# Initialize Next.js project in the project folder
npx create-next-app@latest . --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"

# Initialize shadcn/ui (choose Default style, Slate color, CSS variables: Yes)
npx shadcn@latest init
```

**Final Directory Structure:**
```
dashboard_03/
├── .qoder/                    # Design documents (preserved)
│   └── quests/
│       └── dashboard-setup.md
└── project/                   # Next.js application
    ├── .next/
    ├── node_modules/
    ├── public/
    ├── src/
    │   ├── app/
    │   ├── components/
    │   └── lib/
    ├── .env.local
    ├── middleware.ts
    ├── package.json
    ├── next.config.js
    └── tailwind.config.js
```

#### Step 2: Install Dependencies
```bash
# Make sure you're in the project directory
cd d:\code\qoder\dashboard_03\project

# Install authentication and database
npm install @clerk/nextjs @supabase/supabase-js

# Install utility packages
npm install lucide-react class-variance-authority clsx tailwind-merge date-fns

# Install required shadcn/ui components
npx shadcn@latest add card button input label table dialog sheet sidebar badge avatar dropdown-menu
```

#### Step 3: Environment Configuration
Create `.env.local` file in the `project` directory:
```bash
# Install authentication and database
npm install @clerk/nextjs @supabase/supabase-js

# Install utility packages
npm install lucide-react class-variance-authority clsx tailwind-merge date-fns

# Install required shadcn/ui components
npx shadcn@latest add card button input label table dialog sheet sidebar badge avatar dropdown-menu
```

#### Step 3: Environment Configuration
Create `.env.local` file:
```env
# Clerk Configuration
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_c21pbGluZy1tYW4tMS5jbGVyay5hY2NvdW50cy5kZXYk
CLERK_SECRET_KEY=sk_test_6IWrrvFFrUxTpgtbQ4EgfqGOrrTMaQnjqTFjKjSN4x

# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=https://lgeezgykozpszjtjvnlw.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImxnZWV6Z3lrb3pwc3pqdGp2bmx3Iiwicm9sZSI6ImFub24iLCJpYXQiOjE3NTc5ODYxMDAsImV4cCI6MjA3MzU2MjEwMH0.A2x7pa3NblsX9Pah7uHGCwhTu3DvjdT0kT1TTbGej1U
SUPABASE_SERVICE_ROLE_KEY=sb_secret_h-ZhvHOSO3fxrdhdPdEFyw_TY1-pxSy
```

#### Step 4: Core File Setup

**Create `project/src/middleware.ts` (in src folder, not project root):**
```typescript
import { clerkMiddleware, createRouteMatcher } from '@clerk/nextjs/server';

const isPublicRoute = createRouteMatcher([
  '/sign-in(.*)', 
  '/sign-up(.*)',
  '/'
]);

export default clerkMiddleware(async (auth, request) => {
  if (!isPublicRoute(request)) {
    await auth.protect();
  }
});

export const config = {
  matcher: [
    '/((?!_next|[^?]*\\.(?:html?|css|js(?!on)|jpe?g|webp|png|gif|svg|ttf|woff2?|ico|csv|docx?|xlsx?|zip|webmanifest)).*)',
    '/(api|trpc)(.*)',
  ],
};
```

**Create `project/src/lib/supabase.ts`:****
```typescript
import { createClient } from '@supabase/supabase-js';

const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL!;
const supabaseAnonKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!;

export const supabase = createClient(supabaseUrl, supabaseAnonKey);

// For server-side operations that need to bypass RLS
export const supabaseAdmin = createClient(
  supabaseUrl,
  process.env.SUPABASE_SERVICE_ROLE_KEY!,
  {
    auth: {
      autoRefreshToken: false,
      persistSession: false
    }
  }
);

// Database types
export interface UserProfile {
  id: string;
  clerk_user_id: string;
  email: string;
  full_name?: string;
  role: 'superadmin' | 'area sales manager' | 'area sales supervisor';
  area_id?: number;
  created_at: string;
  updated_at: string;
}

export interface MasterArea {
  id: number;
  name: string;
  erp_id: number;
  created_at: string;
  updated_at: string;
}

export interface RawMaterial {
  id: number;
  name: string;
  erp_id: number;
  current_stock: number;
  unit: string;
  area_id: number;
  created_at: string;
  updated_at: string;
}

export interface FinishedGoods {
  id: number;
  name: string;
  erp_id: number;
  current_stock: number;
  unit: string;
  area_id: number;
  created_at: string;
  updated_at: string;
}
```

**Update `project/src/app/layout.tsx`:****
```typescript
import type { Metadata } from "next";
import { Inter } from "next/font/google";
import { ClerkProvider } from "@clerk/nextjs";
import "./globals.css";

const inter = Inter({ subsets: ["latin"] });

export const metadata: Metadata = {
  title: "Inventory Dashboard",
  description: "Monitor stock quantities for raw materials and finished goods",
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <ClerkProvider>
      <html lang="en">
        <body className={inter.className}>
          {children}
        </body>
      </html>
    </ClerkProvider>
  );
}
```

**Update `project/src/app/page.tsx` (Test Page):**
```typescript
import { SignInButton, SignUpButton, UserButton, SignedIn, SignedOut } from "@clerk/nextjs";

export default function Home() {
  return (
    <main className="flex min-h-screen flex-col items-center justify-center p-24">
      <div className="z-10 max-w-5xl w-full items-center justify-between font-mono text-sm">
        <h1 className="text-4xl font-bold text-center mb-8">
          Inventory Dashboard
        </h1>
        
        <div className="flex flex-col items-center gap-4">
          <SignedOut>
            <div className="flex gap-4">
              <SignInButton mode="modal">
                <button className="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded">
                  Sign In
                </button>
              </SignInButton>
              <SignUpButton mode="modal">
                <button className="bg-green-500 hover:bg-green-700 text-white font-bold py-2 px-4 rounded">
                  Sign Up
                </button>
              </SignUpButton>
            </div>
          </SignedOut>
          
          <SignedIn>
            <div className="flex flex-col items-center gap-4">
              <p className="text-lg">Welcome to your dashboard!</p>
              <UserButton afterSignOutUrl="/" />
            </div>
          </SignedIn>
        </div>
      </div>
    </main>
  );
}
```

#### Step 5: User Synchronization Setup

**Create `project/src/app/api/webhooks/clerk/route.ts` (Webhook for user sync):**
```typescript
import { Webhook } from 'svix';
import { headers } from 'next/headers';
import { WebhookEvent } from '@clerk/nextjs/server';
import { supabaseAdmin } from '@/lib/supabase';

export async function POST(req: Request) {
  const WEBHOOK_SECRET = process.env.CLERK_WEBHOOK_SECRET;

  if (!WEBHOOK_SECRET) {
    throw new Error('Please add CLERK_WEBHOOK_SECRET from Clerk Dashboard to .env or .env.local');
  }

  // Get the headers - await for Next.js 15 compatibility
  const headerPayload = await headers();
  const svix_id = headerPayload.get('svix-id');
  const svix_timestamp = headerPayload.get('svix-timestamp');
  const svix_signature = headerPayload.get('svix-signature');

  // If there are no headers, error out
  if (!svix_id || !svix_timestamp || !svix_signature) {
    return new Response('Error occured -- no svix headers', {
      status: 400,
    });
  }

  // Get the body
  const payload = await req.text();
  const body = JSON.parse(payload);

  // Create a new Svix instance with your secret.
  const wh = new Webhook(WEBHOOK_SECRET);

  let evt: WebhookEvent;

  // Verify the payload with the headers
  try {
    evt = wh.verify(payload, {
      'svix-id': svix_id,
      'svix-timestamp': svix_timestamp,
      'svix-signature': svix_signature,
    }) as WebhookEvent;
  } catch (err) {
    console.error('Error verifying webhook:', err);
    return new Response('Error occured', {
      status: 400,
    });
  }

  // Handle the webhook
  const { id } = evt.data;
  const eventType = evt.type;

  if (eventType === 'user.created') {
    const { id, email_addresses, first_name, last_name } = evt.data;
    
    // Extract email - allow null/undefined
    let email: string | null = null;
    try {
      email = email_addresses?.[0]?.email_address || 
              email_addresses?.find(e => e.id === evt.data.primary_email_address_id)?.email_address ||
              null;
    } catch (error) {
      console.warn('Could not extract email from webhook data:', error);
    }
    
    const fullName = `${first_name || ''} ${last_name || ''}`.trim() || null;

    console.log('Webhook user.created:', { id, email, fullName });

    try {
      // Insert user into Supabase - email can be null
      const { error } = await supabaseAdmin
        .from('user_profiles')
        .insert({
          clerk_user_id: id,
          email: email, // Can be null now
          full_name: fullName,
          role: 'area sales supervisor', // Default role
        });

      if (error) {
        console.error('Error creating user profile via webhook:', error);
        return new Response('Error creating user profile', { status: 500 });
      }

      console.log('User profile created successfully via webhook for user:', id);
    } catch (error) {
      console.error('Webhook database error:', error);
      return new Response('Database error', { status: 500 });
    }
  }

  if (eventType === 'user.updated') {
    const { id, email_addresses, first_name, last_name } = evt.data;
    
    // Extract email - allow null/undefined
    let email: string | null = null;
    try {
      email = email_addresses?.[0]?.email_address || 
              email_addresses?.find(e => e.id === evt.data.primary_email_address_id)?.email_address ||
              null;
    } catch (error) {
      console.warn('Could not extract email from webhook update data:', error);
    }
    
    const fullName = `${first_name || ''} ${last_name || ''}`.trim() || null;

    try {
      // Update user in Supabase - email can be null
      const { error } = await supabaseAdmin
        .from('user_profiles')
        .update({
          email: email, // Can be null now
          full_name: fullName,
          updated_at: new Date().toISOString(),
        })
        .eq('clerk_user_id', id);

      if (error) {
        console.error('Error updating user profile via webhook:', error);
        return new Response('Error updating user profile', { status: 500 });
      }

      console.log('User profile updated successfully via webhook for user:', id);
    } catch (error) {
      console.error('Webhook update database error:', error);
      return new Response('Database error', { status: 500 });
    }
  }

  if (eventType === 'user.deleted') {
    try {
      // Delete user from Supabase
      const { error } = await supabaseAdmin
        .from('user_profiles')
        .delete()
        .eq('clerk_user_id', id);

      if (error) {
        console.error('Error deleting user profile via webhook:', error);
        return new Response('Error deleting user profile', { status: 500 });
      }

      console.log('User profile deleted successfully via webhook for ID:', id);
    } catch (error) {
      console.error('Webhook delete database error:', error);
      return new Response('Database error', { status: 500 });
    }
  }

  return new Response('', { status: 200 });
}
```

**Create `project/src/app/api/auth/sync-user/route.ts` (Manual sync fallback):**
```typescript
import { auth, currentUser } from '@clerk/nextjs/server';
import { supabaseAdmin } from '@/lib/supabase';
import { NextResponse } from 'next/server';

export async function POST() {
  try {
    console.log('=== Sync user API called ===');
    
    const { userId } = await auth();
    
    if (!userId) {
      console.log('❌ No userId found');
      return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
    }

    console.log('✅ User ID:', userId);
    
    const user = await currentUser();
    
    if (!user) {
      console.log('❌ No current user found');
      return NextResponse.json({ error: 'User not found' }, { status: 404 });
    }

    // Extract email - allow null/undefined
    let email: string | null = null;
    try {
      email = user.emailAddresses?.[0]?.emailAddress || 
              user.emailAddresses?.find(e => e.id === user.primaryEmailAddressId)?.emailAddress ||
              null;
    } catch (error) {
      console.warn('Could not extract email:', error);
    }
    
    const fullName = `${user.firstName || ''} ${user.lastName || ''}`.trim() || null;

    console.log('📋 User data:', { userId, email, fullName });

    // Check if user already exists
    console.log('🔍 Checking if user exists...');
    const { data: existingUser, error: checkError } = await supabaseAdmin
      .from('user_profiles')
      .select('*')
      .eq('clerk_user_id', userId)
      .single();

    if (checkError && checkError.code !== 'PGRST116') {
      console.error('❌ Error checking existing user:', checkError);
      return NextResponse.json({ 
        error: 'Database check error', 
        details: checkError,
        step: 'checking_existing_user'
      }, { status: 500 });
    }

    if (existingUser) {
      console.log('ℹ️ User already exists:', existingUser.id);
      return NextResponse.json({ 
        message: 'User already exists', 
        user: existingUser,
        action: 'found_existing'
      }, { status: 200 });
    }

    // Create user profile
    console.log('➕ Creating new user profile...');
    
    const insertData = {
      clerk_user_id: userId,
      email: email, // Can be null now
      full_name: fullName,
      role: 'area sales supervisor' as const, // Default role
    };
    
    console.log('📤 Insert data:', insertData);
    
    const { data, error } = await supabaseAdmin
      .from('user_profiles')
      .insert(insertData)
      .select()
      .single();

    if (error) {
      console.error('❌ Error creating user profile:', error);
      return NextResponse.json({ 
        error: 'Failed to create user profile', 
        details: error,
        userData: insertData,
        step: 'creating_user_profile'
      }, { status: 500 });
    }

    console.log('✅ User profile created successfully:', data.id);
    
    return NextResponse.json({ 
      message: 'User synced successfully', 
      user: data,
      action: 'created_new'
    }, { status: 201 });
  } catch (error: any) {
    console.error('💥 Sync user error:', error);
    return NextResponse.json({ 
      error: 'Internal server error', 
      details: error.message,
      stack: error.stack
    }, { status: 500 });
  }
}
```

**Create `project/src/components/UserSyncWrapper.tsx` (Auto-sync component):**
```typescript
'use client';

import { useUser } from '@clerk/nextjs';
import { useEffect, useState } from 'react';

export function UserSyncWrapper({ children }: { children: React.ReactNode }) {
  const { isLoaded, isSignedIn, user } = useUser();
  const [syncAttempted, setSyncAttempted] = useState(false);

  useEffect(() => {
    const syncUser = async () => {
      if (isLoaded && isSignedIn && user && !syncAttempted) {
        setSyncAttempted(true);
        
        try {
          const response = await fetch('/api/auth/sync-user', {
            method: 'POST',
          });
          
          if (response.ok) {
            console.log('User synced successfully');
          } else {
            console.error('Failed to sync user');
          }
        } catch (error) {
          console.error('Error syncing user:', error);
        }
      }
    };

    syncUser();
  }, [isLoaded, isSignedIn, user, syncAttempted]);

  return <>{children}</>;
}
```

**Update `project/src/app/layout.tsx` to include UserSyncWrapper:**
```typescript
import type { Metadata } from "next";
import { Inter } from "next/font/google";
import { ClerkProvider } from "@clerk/nextjs";
import { UserSyncWrapper } from "@/components/UserSyncWrapper";
import "./globals.css";

const inter = Inter({ subsets: ["latin"] });

export const metadata: Metadata = {
  title: "Inventory Dashboard",
  description: "Monitor stock quantities for raw materials and finished goods",
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <ClerkProvider>
      <html lang="en">
        <body className={inter.className}>
          <UserSyncWrapper>
            {children}
          </UserSyncWrapper>
        </body>
      </html>
    </ClerkProvider>
  );
}
```

#### Step 6: Troubleshooting & Debug Setup

**Create `project/src/app/debug/page.tsx` (Debug page to test sync):**
```typescript
'use client';

import { useUser } from '@clerk/nextjs';
import { useState } from 'react';

export default function DebugPage() {
  const { user, isLoaded, isSignedIn } = useUser();
  const [syncResult, setSyncResult] = useState<any>(null);
  const [loading, setLoading] = useState(false);

  const testSync = async () => {
    setLoading(true);
    try {
      const response = await fetch('/api/auth/sync-user', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
      });
      
      const result = await response.json();
      setSyncResult({ status: response.status, data: result });
    } catch (error: any) {
      setSyncResult({ error: error.message });
    }
    setLoading(false);
  };

  const checkSupabase = async () => {
    setLoading(true);
    try {
      const response = await fetch('/api/auth/check-user', {
        method: 'GET',
      });
      
      const result = await response.json();
      setSyncResult({ status: response.status, data: result });
    } catch (error: any) {
      setSyncResult({ error: error.message });
    }
    setLoading(false);
  };

  const testDB = async () => {
    setLoading(true);
    try {
      const response = await fetch('/api/test-db', {
        method: 'GET',
      });
      
      const result = await response.json();
      setSyncResult({ status: response.status, data: result });
    } catch (error: any) {
      setSyncResult({ error: error.message });
    }
    setLoading(false);
  };

  if (!isLoaded) return <div className="p-8">Loading...</div>;
  if (!isSignedIn) return <div className="p-8">Please sign in to debug</div>;

  // Extract user data safely
  const userData = {
    id: user?.id,
    email: user?.emailAddresses?.[0]?.emailAddress || 'No email available',
    emailAddresses: user?.emailAddresses?.map(e => ({
      id: e.id,
      emailAddress: e.emailAddress,
      verification: e.verification?.status
    })) || [],
    firstName: user?.firstName || 'No first name',
    lastName: user?.lastName || 'No last name',
    createdAt: user?.createdAt,
    primaryEmailId: user?.primaryEmailAddressId
  };

  return (
    <div className="p-8 max-w-4xl mx-auto">
      <h1 className="text-2xl font-bold mb-6">Debug User Sync</h1>
      
      <div className="space-y-4">
        <div className="bg-gray-100 p-4 rounded">
          <h2 className="font-semibold mb-2">Clerk User Info:</h2>
          <pre className="text-sm overflow-auto">
            {JSON.stringify(userData, null, 2)}
          </pre>
        </div>
        
        <div className="space-x-4">
          <button 
            onClick={testSync} 
            disabled={loading}
            className="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded disabled:opacity-50"
          >
            {loading ? 'Testing...' : 'Test Manual Sync'}
          </button>
          <button 
            onClick={checkSupabase} 
            disabled={loading}
            className="bg-green-500 hover:bg-green-700 text-white font-bold py-2 px-4 rounded disabled:opacity-50"
          >
            {loading ? 'Checking...' : 'Check Supabase User'}
          </button>
          <button 
            onClick={testDB} 
            disabled={loading}
            className="bg-purple-500 hover:bg-purple-700 text-white font-bold py-2 px-4 rounded disabled:opacity-50"
          >
            {loading ? 'Testing...' : 'Test Database'}
          </button>
        </div>
        
        {syncResult && (
          <div className="bg-gray-100 p-4 rounded">
            <h2 className="font-semibold mb-2">Result:</h2>
            <pre className="text-sm overflow-auto">
              {JSON.stringify(syncResult, null, 2)}
            </pre>
          </div>
        )}
      </div>
    </div>
  );
}
```

**Create `project/src/app/api/auth/check-user/route.ts` (Check if user exists in Supabase):**
```typescript
import { auth } from '@clerk/nextjs/server';
import { supabaseAdmin } from '@/lib/supabase';
import { NextResponse } from 'next/server';

export async function GET() {
  try {
    const { userId } = await auth();
    
    if (!userId) {
      return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
    }

    console.log('Checking user in Supabase:', userId);

    // Check if user exists in Supabase
    const { data: user, error } = await supabaseAdmin
      .from('user_profiles')
      .select('*')
      .eq('clerk_user_id', userId)
      .single();

    if (error && error.code !== 'PGRST116') { // PGRST116 = no rows found
      console.error('Error checking user:', error);
      return NextResponse.json({ error: 'Database error', details: error }, { status: 500 });
    }

    return NextResponse.json({ 
      exists: !!user,
      user: user || null,
      clerkUserId: userId,
      error: error || null,
      note: user?.email ? 'User has email' : 'User has no email (this is OK)'
    }, { status: 200 });
  } catch (error: any) {
    console.error('Check user error:', error);
    return NextResponse.json({ error: 'Internal server error', details: error.message }, { status: 500 });
  }
}
```

**Create `project/src/app/api/test-db/route.ts` (Test Supabase connection):**
```typescript
import { supabaseAdmin } from '@/lib/supabase';
import { NextResponse } from 'next/server';

export async function GET() {
  try {
    console.log('Testing database connection...');
    
    // Test basic connection
    const { data, error, count } = await supabaseAdmin
      .from('user_profiles')
      .select('*', { count: 'exact' })
      .limit(5);

    if (error) {
      console.error('Database connection error:', error);
      return NextResponse.json({ 
        error: 'Database connection failed', 
        details: error,
        supabaseUrl: process.env.NEXT_PUBLIC_SUPABASE_URL,
        hasServiceKey: !!process.env.SUPABASE_SERVICE_ROLE_KEY
      }, { status: 500 });
    }

    // Analyze email status
    const usersWithEmail = data?.filter(u => u.email) || [];
    const usersWithoutEmail = data?.filter(u => !u.email) || [];

    return NextResponse.json({ 
      message: 'Database connection successful',
      totalUsers: count,
      usersWithEmail: usersWithEmail.length,
      usersWithoutEmail: usersWithoutEmail.length,
      sampleUsers: data?.map(u => ({
        id: u.id,
        clerk_user_id: u.clerk_user_id,
        email: u.email || 'NULL',
        full_name: u.full_name || 'NULL',
        role: u.role
      })),
      timestamp: new Date().toISOString(),
      supabaseUrl: process.env.NEXT_PUBLIC_SUPABASE_URL,
      emailPolicy: 'Email can be NULL - this is expected and OK'
    }, { status: 200 });
  } catch (error: any) {
    console.error('Test database error:', error);
    return NextResponse.json({ 
      error: 'Test failed', 
      details: error.message,
      stack: error.stack
    }, { status: 500 });
  }
}
```

**Update `project/src/app/api/auth/sync-user/route.ts` with better debugging:**
```typescript
import { auth, currentUser } from '@clerk/nextjs/server';
import { supabaseAdmin } from '@/lib/supabase';
import { NextResponse } from 'next/server';

export async function POST() {
  try {
    console.log('=== Sync user API called ===');
    
    const { userId } = await auth();
    
    if (!userId) {
      console.log('❌ No userId found');
      return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
    }

    console.log('✅ User ID:', userId);
    
    const user = await currentUser();
    
    if (!user) {
      console.log('❌ No current user found');
      return NextResponse.json({ error: 'User not found' }, { status: 404 });
    }

    // Extract email - allow null/undefined (no validation needed)
    let email: string | null = null;
    try {
      email = user.emailAddresses?.[0]?.emailAddress || 
              user.emailAddresses?.find(e => e.id === user.primaryEmailAddressId)?.emailAddress ||
              null;
    } catch (error) {
      console.warn('Could not extract email (this is OK):', error);
    }
    
    const fullName = `${user.firstName || ''} ${user.lastName || ''}`.trim() || null;

    console.log('📋 User data:', { userId, email: email || 'NULL', fullName: fullName || 'NULL' });

    // Check if user already exists
    console.log('🔍 Checking if user exists...');
    const { data: existingUser, error: checkError } = await supabaseAdmin
      .from('user_profiles')
      .select('*')
      .eq('clerk_user_id', userId)
      .single();

    if (checkError && checkError.code !== 'PGRST116') {
      console.error('❌ Error checking existing user:', checkError);
      return NextResponse.json({ 
        error: 'Database check error', 
        details: checkError,
        step: 'checking_existing_user'
      }, { status: 500 });
    }

    if (existingUser) {
      console.log('ℹ️ User already exists:', existingUser.id);
      return NextResponse.json({ 
        message: 'User already exists', 
        user: existingUser,
        action: 'found_existing'
      }, { status: 200 });
    }

    // Create user profile (no email validation - null is allowed)
    console.log('➕ Creating new user profile...');
    
    const insertData = {
      clerk_user_id: userId,
      email: email, // Can be null - no validation needed
      full_name: fullName,
      role: 'area sales supervisor' as const, // Default role
    };
    
    console.log('📤 Insert data:', insertData);
    
    const { data, error } = await supabaseAdmin
      .from('user_profiles')
      .insert(insertData)
      .select()
      .single();

    if (error) {
      console.error('❌ Error creating user profile:', error);
      return NextResponse.json({ 
        error: 'Failed to create user profile', 
        details: error,
        userData: insertData,
        step: 'creating_user_profile'
      }, { status: 500 });
    }

    console.log('✅ User profile created successfully:', data.id);
    
    return NextResponse.json({ 
      message: 'User synced successfully', 
      user: data,
      action: 'created_new'
    }, { status: 201 });
  } catch (error: any) {
    console.error('💥 Sync user error:', error);
    return NextResponse.json({ 
      error: 'Internal server error', 
      details: error.message,
      stack: error.stack
    }, { status: 500 });
  }
}
```

**Also update the webhook to handle email properly - `project/src/app/api/webhooks/clerk/route.ts`:**
```typescript
import { Webhook } from 'svix';
import { headers } from 'next/headers';
import { WebhookEvent } from '@clerk/nextjs/server';
import { supabaseAdmin } from '@/lib/supabase';

export async function POST(req: Request) {
  const WEBHOOK_SECRET = process.env.CLERK_WEBHOOK_SECRET;

  if (!WEBHOOK_SECRET) {
    throw new Error('Please add CLERK_WEBHOOK_SECRET from Clerk Dashboard to .env or .env.local');
  }

  // Get the headers
  const headerPayload = headers();
  const svix_id = headerPayload.get('svix-id');
  const svix_timestamp = headerPayload.get('svix-timestamp');
  const svix_signature = headerPayload.get('svix-signature');

  // If there are no headers, error out
  if (!svix_id || !svix_timestamp || !svix_signature) {
    return new Response('Error occured -- no svix headers', {
      status: 400,
    });
  }

  // Get the body
  const payload = await req.text();
  const body = JSON.parse(payload);

  // Create a new Svix instance with your secret.
  const wh = new Webhook(WEBHOOK_SECRET);

  let evt: WebhookEvent;

  // Verify the payload with the headers
  try {
    evt = wh.verify(payload, {
      'svix-id': svix_id,
      'svix-timestamp': svix_timestamp,
      'svix-signature': svix_signature,
    }) as WebhookEvent;
  } catch (err) {
    console.error('Error verifying webhook:', err);
    return new Response('Error occured', {
      status: 400,
    });
  }

  // Handle the webhook
  const { id } = evt.data;
  const eventType = evt.type;

  if (eventType === 'user.created') {
    const { id, email_addresses, first_name, last_name } = evt.data;
    
    // Enhanced email extraction
    let email = email_addresses?.[0]?.email_address;
    
    // Fallback: find primary email
    if (!email) {
      const primaryEmail = email_addresses?.find(e => e.id === evt.data.primary_email_address_id);
      email = primaryEmail?.email_address;
    }
    
    // Final fallback: any email
    if (!email && email_addresses?.length > 0) {
      email = email_addresses[0].email_address;
    }
    
    const fullName = `${first_name || ''} ${last_name || ''}`.trim();

    console.log('Webhook user.created:', { id, email, fullName, email_addresses });

    // Validate email exists
    if (!email) {
      console.error('No email found in webhook data:', evt.data);
      return new Response('No email address found', { status: 400 });
    }

    try {
      // Insert user into Supabase
      const { error } = await supabaseAdmin
        .from('user_profiles')
        .insert({
          clerk_user_id: id,
          email: email,
          full_name: fullName || null,
          role: 'area sales supervisor', // Default role
        });

      if (error) {
        console.error('Error creating user profile via webhook:', error);
        return new Response('Error creating user profile', { status: 500 });
      }

      console.log('User profile created successfully via webhook for:', email);
    } catch (error) {
      console.error('Webhook database error:', error);
      return new Response('Database error', { status: 500 });
    }
  }

  if (eventType === 'user.updated') {
    const { id, email_addresses, first_name, last_name } = evt.data;
    
    // Enhanced email extraction
    let email = email_addresses?.[0]?.email_address;
    
    if (!email) {
      const primaryEmail = email_addresses?.find(e => e.id === evt.data.primary_email_address_id);
      email = primaryEmail?.email_address;
    }
    
    if (!email && email_addresses?.length > 0) {
      email = email_addresses[0].email_address;
    }
    
    const fullName = `${first_name || ''} ${last_name || ''}`.trim();

    if (!email) {
      console.error('No email found in webhook update data:', evt.data);
      return new Response('No email address found', { status: 400 });
    }

    try {
      // Update user in Supabase
      const { error } = await supabaseAdmin
        .from('user_profiles')
        .update({
          email: email,
          full_name: fullName || null,
          updated_at: new Date().toISOString(),
        })
        .eq('clerk_user_id', id);

      if (error) {
        console.error('Error updating user profile via webhook:', error);
        return new Response('Error updating user profile', { status: 500 });
      }

      console.log('User profile updated successfully via webhook for:', email);
    } catch (error) {
      console.error('Webhook update database error:', error);
      return new Response('Database error', { status: 500 });
    }
  }

  if (eventType === 'user.deleted') {
    try {
      // Delete user from Supabase
      const { error } = await supabaseAdmin
        .from('user_profiles')
        .delete()
        .eq('clerk_user_id', id);

      if (error) {
        console.error('Error deleting user profile via webhook:', error);
        return new Response('Error deleting user profile', { status: 500 });
      }

      console.log('User profile deleted successfully via webhook for ID:', id);
    } catch (error) {
      console.error('Webhook delete database error:', error);
      return new Response('Database error', { status: 500 });
    }
  }

  return new Response('', { status: 200 });
}
```

#### Step 8: Fix Database Schema - Allow NULL Email

**If you already created the table, update it to allow NULL email:**
```sql
-- Run this in Supabase SQL editor to make email optional
ALTER TABLE user_profiles ALTER COLUMN email DROP NOT NULL;
```

**Verify the change worked:**
```sql
-- Check the table structure
\d user_profiles;
-- or
SELECT column_name, is_nullable, data_type 
FROM information_schema.columns 
WHERE table_name = 'user_profiles' AND column_name = 'email';
```

**🔧 Debug Process:**

1. **Test Database Connection First:**
   - Visit: `http://localhost:3000/api/test-db`
   - Should show successful connection and user count

2. **Use Debug Page:**
   - Sign in to your app
   - Visit: `http://localhost:3000/debug`
   - Click "Test Database" first
   - Then "Check Supabase User"
   - Finally "Test Manual Sync"

3. **Check Console Logs:**
   - Open browser dev tools
   - Check console for detailed sync logs
   - Look for API errors in Network tab

4. **Common Issues:**
   - ❌ **Wrong Service Key**: Check `SUPABASE_SERVICE_ROLE_KEY`
   - ❌ **Table Missing**: Verify `user_profiles` table exists
   - ❌ **RLS Blocking**: Check Row Level Security policies
   - ❌ **Column Mismatch**: Verify table structure

5. **Verify Environment Variables:**
```bash
# Check if variables are loaded
echo "Supabase URL: $NEXT_PUBLIC_SUPABASE_URL"
echo "Has Service Key: $([ -n "$SUPABASE_SERVICE_ROLE_KEY" ] && echo 'Yes' || echo 'No')"
```

#### Step 8: Update Environment Variables
Add to `.env.local`:
```env
# Clerk Configuration
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_c21pbGluZy1tYW4tMS5jbGVyay5hY2NvdW50cy5kZXYk
CLERK_SECRET_KEY=sk_test_6IWrrvFFrUxTpgtbQ4EgfqGOrrTMaQnjqTFjKjSN4x
CLERK_WEBHOOK_SECRET=whsec_your_webhook_secret_here

# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=https://lgeezgykozpszjtjvnlw.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImxnZWV6Z3lrb3pwc3pqdGp2bmx3Iiwicm9sZSI6ImFub24iLCJpYXQiOjE3NTc5ODYxMDAsImV4cCI6MjA3MzU2MjEwMH0.A2x7pa3NblsX9Pah7uHGCwhTu3DvjdT0kT1TTbGej1U
SUPABASE_SERVICE_ROLE_KEY=sb_secret_h-ZhvHOSO3fxrdhdPdEFyw_TY1-pxSy
```

#### Step 7: Install Additional Dependencies
```bash
cd d:\code\qoder\dashboard_03\project
npm install svix
```

#### Step 8: Clerk Webhook Configuration
1. Go to Clerk Dashboard → Webhooks
2. Add new webhook endpoint: `https://your-domain.com/api/webhooks/clerk`
3. Select events: `user.created`, `user.updated`, `user.deleted`
4. Copy the webhook secret and add to `CLERK_WEBHOOK_SECRET` in `.env.local`

#### Step 9: Database Setup in Supabase

**Execute these SQL commands in Supabase SQL Editor:**

```sql
-- Create user_profiles table with optional email
CREATE TABLE user_profiles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    clerk_user_id VARCHAR NOT NULL UNIQUE,
    email VARCHAR, -- Made optional (can be NULL)
    full_name VARCHAR,
    role VARCHAR CHECK (role IN ('superadmin', 'area sales manager', 'area sales supervisor')) DEFAULT 'area sales supervisor',
    area_id INTEGER,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Create master_areas table
CREATE TABLE master_areas (
    id SERIAL PRIMARY KEY,
    name VARCHAR NOT NULL,
    erp_id INTEGER NOT NULL UNIQUE,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Create raw_materials table
CREATE TABLE raw_materials (
    id SERIAL PRIMARY KEY,
    name VARCHAR NOT NULL,
    erp_id INTEGER NOT NULL UNIQUE,
    current_stock INTEGER DEFAULT 0,
    unit VARCHAR DEFAULT 'pieces',
    area_id INTEGER REFERENCES master_areas(id),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Create finished_goods table
CREATE TABLE finished_goods (
    id SERIAL PRIMARY KEY,
    name VARCHAR NOT NULL,
    erp_id INTEGER NOT NULL UNIQUE,
    current_stock INTEGER DEFAULT 0,
    unit VARCHAR DEFAULT 'pieces',
    area_id INTEGER REFERENCES master_areas(id),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Add foreign key constraint for user_profiles
ALTER TABLE user_profiles ADD CONSTRAINT fk_user_area 
    FOREIGN KEY (area_id) REFERENCES master_areas(id);

-- Enable Row Level Security
ALTER TABLE user_profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE master_areas ENABLE ROW LEVEL SECURITY;
ALTER TABLE raw_materials ENABLE ROW LEVEL SECURITY;
ALTER TABLE finished_goods ENABLE ROW LEVEL SECURITY;

-- Create RLS policies
-- Users can only see their own profile
CREATE POLICY "Users can view own profile" ON user_profiles
    FOR SELECT USING (auth.uid()::text = clerk_user_id);

-- Superadmins can see all profiles
CREATE POLICY "Superadmins can view all profiles" ON user_profiles
    FOR ALL USING (
        EXISTS (
            SELECT 1 FROM user_profiles 
            WHERE clerk_user_id = auth.uid()::text 
            AND role = 'superadmin'
        )
    );

-- Area-based access for inventory
CREATE POLICY "Area-based raw materials access" ON raw_materials
    FOR SELECT USING (
        EXISTS (
            SELECT 1 FROM user_profiles up
            WHERE up.clerk_user_id = auth.uid()::text 
            AND (up.role = 'superadmin' OR up.area_id = raw_materials.area_id)
        )
    );

CREATE POLICY "Area-based finished goods access" ON finished_goods
    FOR SELECT USING (
        EXISTS (
            SELECT 1 FROM user_profiles up
            WHERE up.clerk_user_id = auth.uid()::text 
            AND (up.role = 'superadmin' OR up.area_id = finished_goods.area_id)
        )
    );

-- Areas access
CREATE POLICY "Area access policy" ON master_areas
    FOR SELECT USING (
        EXISTS (
            SELECT 1 FROM user_profiles up
            WHERE up.clerk_user_id = auth.uid()::text 
            AND (up.role = 'superadmin' OR up.area_id = master_areas.id)
        )
    );
```

#### Step 6: Test the Setup
```bash
# Make sure you're in the project directory
cd d:\code\qoder\dashboard_03\project

# Run the development server
npm run dev
```

**Access your application at:** `http://localhost:3000`

#### Step 7: Insert Sample Data (Optional)
```sql
-- Insert sample areas
INSERT INTO master_areas (name, erp_id) VALUES 
('North Region', 1001),
('South Region', 1002),
('East Region', 1003),
('West Region', 1004);

-- Insert sample raw materials
INSERT INTO raw_materials (name, erp_id, current_stock, unit, area_id) VALUES 
('Steel Rods', 2001, 150, 'kg', 1),
('Aluminum Sheets', 2002, 75, 'pieces', 1),
('Copper Wire', 2003, 200, 'meters', 2),
('Plastic Pellets', 2004, 500, 'kg', 2);

-- Insert sample finished goods
INSERT INTO finished_goods (name, erp_id, current_stock, unit, area_id) VALUES 
('Motor Assembly', 3001, 25, 'pieces', 1),
('Control Panel', 3002, 40, 'pieces', 1),
('Cable Harness', 3003, 60, 'pieces', 2),
('Junction Box', 3004, 80, 'pieces', 2);
```

### Testing Checklist

✅ **After Setup, Test These:**
1. Navigate to `http://localhost:3000`
2. Click "Sign Up" and create a test account
3. Verify you can sign in/out
4. Check that user profile is created in Supabase
5. Test responsive design on mobile/desktop

### Next Development Phase
Once testing is complete, we can proceed with:
- Dashboard layout components
- Inventory display functionality
- Admin user management
- Area management features

## Dashboard Implementation

### Step 10: Dashboard Layout Components

**Create `project/src/components/layout/Header.tsx`:**
```typescript
'use client';

import { UserButton, useUser } from '@clerk/nextjs';
import { Menu, Bell, Search } from 'lucide-react';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';

interface HeaderProps {
  onMenuClick: () => void;
}

export function Header({ onMenuClick }: HeaderProps) {
  const { user } = useUser();

  return (
    <header className="bg-white border-b border-gray-200 px-4 py-3">
      <div className="flex items-center justify-between">
        {/* Left side - Menu & Logo */}
        <div className="flex items-center space-x-3">
          <Button
            variant="ghost"
            size="sm"
            onClick={onMenuClick}
            className="md:hidden"
          >
            <Menu className="h-5 w-5" />
          </Button>
          <h1 className="text-lg font-semibold text-gray-900">
            Inventory Dashboard
          </h1>
        </div>

        {/* Middle - Search (hidden on mobile) */}
        <div className="hidden md:flex flex-1 max-w-md mx-4">
          <div className="relative w-full">
            <Search className="absolute left-3 top-1/2 transform -translate-y-1/2 h-4 w-4 text-gray-400" />
            <Input
              placeholder="Search inventory..."
              className="pl-10"
            />
          </div>
        </div>

        {/* Right side - Notifications & User */}
        <div className="flex items-center space-x-3">
          <Button variant="ghost" size="sm" className="relative">
            <Bell className="h-5 w-5" />
            <span className="absolute -top-1 -right-1 h-4 w-4 bg-red-500 text-white text-xs rounded-full flex items-center justify-center">
              3
            </span>
          </Button>
          
          <div className="flex items-center space-x-2">
            <div className="hidden sm:block text-right">
              <p className="text-sm font-medium text-gray-900">
                {user?.firstName} {user?.lastName}
              </p>
              <p className="text-xs text-gray-500">
                {user?.emailAddresses?.[0]?.emailAddress || 'No email'}
              </p>
            </div>
            <UserButton afterSignOutUrl="/" />
          </div>
        </div>
      </div>
    </header>
  );
}
```

**Create `project/src/components/layout/Sidebar.tsx`:**
```typescript
'use client';

import { useState } from 'react';
import { useUser } from '@clerk/nextjs';
import Link from 'next/link';
import { usePathname } from 'next/navigation';
import {
  LayoutDashboard,
  Package,
  Boxes,
  Users,
  MapPin,
  Settings,
  ChevronLeft,
  ChevronRight
} from 'lucide-react';
import { Button } from '@/components/ui/button';
import { cn } from '@/lib/utils';

interface SidebarProps {
  isOpen: boolean;
  onClose?: () => void;
}

interface MenuItem {
  name: string;
  href: string;
  icon: React.ComponentType<{ className?: string }>;
  roles?: string[];
}

const menuItems: MenuItem[] = [
  {
    name: 'Dashboard',
    href: '/dashboard',
    icon: LayoutDashboard,
  },
  {
    name: 'Raw Materials',
    href: '/inventory/raw-materials',
    icon: Package,
  },
  {
    name: 'Finished Goods',
    href: '/inventory/finished-goods',
    icon: Boxes,
  },
  {
    name: 'User Management',
    href: '/admin/users',
    icon: Users,
    roles: ['superadmin'],
  },
  {
    name: 'Area Management',
    href: '/admin/areas',
    icon: MapPin,
    roles: ['superadmin'],
  },
  {
    name: 'Settings',
    href: '/settings',
    icon: Settings,
  },
];

export function Sidebar({ isOpen, onClose }: SidebarProps) {
  const { user } = useUser();
  const pathname = usePathname();
  const [collapsed, setCollapsed] = useState(false);

  // Get user role from user metadata or default
  const userRole = user?.publicMetadata?.role as string || 'area sales supervisor';

  const filteredMenuItems = menuItems.filter(item => {
    if (!item.roles) return true;
    return item.roles.includes(userRole);
  });

  return (
    <>
      {/* Mobile overlay */}
      {isOpen && (
        <div 
          className="fixed inset-0 bg-black bg-opacity-50 z-40 md:hidden"
          onClick={onClose}
        />
      )}
      
      {/* Sidebar */}
      <aside className={cn(
        "fixed top-0 left-0 z-50 h-full bg-gray-900 text-white transition-all duration-300",
        "md:relative md:z-auto",
        isOpen ? "translate-x-0" : "-translate-x-full md:translate-x-0",
        collapsed ? "w-16" : "w-64"
      )}>
        <div className="flex flex-col h-full">
          {/* Sidebar header */}
          <div className={cn(
            "flex items-center justify-between p-4 border-b border-gray-700",
            collapsed && "justify-center"
          )}>
            {!collapsed && (
              <span className="text-lg font-semibold">Menu</span>
            )}
            <Button
              variant="ghost"
              size="sm"
              onClick={() => setCollapsed(!collapsed)}
              className="hidden md:flex text-white hover:bg-gray-700"
            >
              {collapsed ? <ChevronRight className="h-4 w-4" /> : <ChevronLeft className="h-4 w-4" />}
            </Button>
          </div>

          {/* Navigation */}
          <nav className="flex-1 px-2 py-4 space-y-1">
            {filteredMenuItems.map((item) => {
              const Icon = item.icon;
              const isActive = pathname === item.href;
              
              return (
                <Link
                  key={item.name}
                  href={item.href}
                  onClick={onClose}
                  className={cn(
                    "flex items-center px-3 py-2 rounded-md text-sm font-medium transition-colors",
                    "hover:bg-gray-700 hover:text-white",
                    isActive ? "bg-gray-700 text-white" : "text-gray-300",
                    collapsed && "justify-center"
                  )}
                >
                  <Icon className={cn("h-5 w-5", !collapsed && "mr-3")} />
                  {!collapsed && item.name}
                </Link>
              );
            })}
          </nav>

          {/* User info */}
          {!collapsed && (
            <div className="p-4 border-t border-gray-700">
              <div className="flex items-center space-x-3">
                <div className="w-8 h-8 bg-gray-600 rounded-full flex items-center justify-center">
                  <span className="text-sm font-medium">
                    {user?.firstName?.[0]}{user?.lastName?.[0]}
                  </span>
                </div>
                <div className="flex-1 min-w-0">
                  <p className="text-sm font-medium text-white truncate">
                    {user?.firstName} {user?.lastName}
                  </p>
                  <p className="text-xs text-gray-400 truncate">
                    {userRole}
                  </p>
                </div>
              </div>
            </div>
          )}
        </div>
      </aside>
    </>
  );
}
```

**Create `project/src/components/layout/Footer.tsx`:**
```typescript
export function Footer() {
  return (
    <footer className="bg-gray-50 border-t border-gray-200 px-4 py-3">
      <div className="flex flex-col sm:flex-row justify-between items-center text-sm text-gray-600">
        <p>&copy; 2024 Inventory Dashboard. All rights reserved.</p>
        <div className="flex space-x-4 mt-2 sm:mt-0">
          <a href="#" className="hover:text-gray-900">Support</a>
          <a href="#" className="hover:text-gray-900">Privacy</a>
          <a href="#" className="hover:text-gray-900">Terms</a>
        </div>
      </div>
    </footer>
  );
}
```

**Create `project/src/components/layout/DashboardLayout.tsx`:**
```typescript
'use client';

import { useState } from 'react';
import { Header } from './Header';
import { Sidebar } from './Sidebar';
import { Footer } from './Footer';

interface DashboardLayoutProps {
  children: React.ReactNode;
}

export function DashboardLayout({ children }: DashboardLayoutProps) {
  const [sidebarOpen, setSidebarOpen] = useState(false);

  return (
    <div className="h-screen flex flex-col">
      {/* Header */}
      <Header onMenuClick={() => setSidebarOpen(true)} />
      
      {/* Main content area */}
      <div className="flex-1 flex overflow-hidden">
        {/* Sidebar */}
        <Sidebar 
          isOpen={sidebarOpen} 
          onClose={() => setSidebarOpen(false)} 
        />
        
        {/* Main content */}
        <main className="flex-1 overflow-auto">
          <div className="p-4 md:p-6">
            {children}
          </div>
        </main>
      </div>
      
      {/* Footer */}
      <Footer />
    </div>
  );
}
```

### Step 11: Dashboard Pages

**Update `project/src/app/dashboard/page.tsx`:**
```typescript
'use client';

import { useUser } from '@clerk/nextjs';
import { useRouter } from 'next/navigation';
import { useEffect } from 'react';
import { DashboardLayout } from '@/components/layout/DashboardLayout';
import { InventoryOverview } from '@/components/dashboard/InventoryOverview';
import { StockCards } from '@/components/dashboard/StockCards';
import { RecentActivity } from '@/components/dashboard/RecentActivity';

export default function DashboardPage() {
  const { isLoaded, isSignedIn, user } = useUser();
  const router = useRouter();

  useEffect(() => {
    // Redirect to home if not signed in (after Clerk is loaded)
    if (isLoaded && !isSignedIn) {
      router.push('/');
    }
  }, [isLoaded, isSignedIn, router]);

  // Show loading while Clerk is initializing
  if (!isLoaded) {
    return (
      <div className="min-h-screen flex items-center justify-center bg-gray-50">
        <div className="text-center">
          <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600 mx-auto mb-4"></div>
          <p className="text-gray-600">Loading dashboard...</p>
        </div>
      </div>
    );
  }

  // If not signed in, show loading while redirecting
  if (!isSignedIn) {
    return (
      <div className="min-h-screen flex items-center justify-center bg-gray-50">
        <div className="text-center">
          <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600 mx-auto mb-4"></div>
          <p className="text-gray-600">Redirecting to login...</p>
        </div>
      </div>
    );
  }

  return (
    <DashboardLayout>
      <div className="space-y-6">
        {/* Page header */}
        <div>
          <h1 className="text-2xl font-bold text-gray-900">Dashboard</h1>
          <p className="text-gray-600">Welcome back, {user?.firstName}! Monitor your inventory levels and activity</p>
        </div>

        {/* Stock overview cards */}
        <StockCards />

        {/* Main dashboard content */}
        <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
          <div className="lg:col-span-2">
            <InventoryOverview />
          </div>
          <div>
            <RecentActivity />
          </div>
        </div>
      </div>
    </DashboardLayout>
  );
}
```

**Create `project/src/components/dashboard/StockCards.tsx`:**
```typescript
'use client';

import { Package, Boxes, TrendingUp, AlertTriangle } from 'lucide-react';
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card';

interface StockCardProps {
  title: string;
  value: string | number;
  subtitle: string;
  icon: React.ComponentType<{ className?: string }>;
  trend?: {
    value: number;
    label: string;
    isPositive: boolean;
  };
}

function StockCard({ title, value, subtitle, icon: Icon, trend }: StockCardProps) {
  return (
    <Card>
      <CardHeader className="flex flex-row items-center justify-between space-y-0 pb-2">
        <CardTitle className="text-sm font-medium">{title}</CardTitle>
        <Icon className="h-4 w-4 text-muted-foreground" />
      </CardHeader>
      <CardContent>
        <div className="text-2xl font-bold">{value}</div>
        <p className="text-xs text-muted-foreground">{subtitle}</p>
        {trend && (
          <div className={`flex items-center text-xs mt-1 ${
            trend.isPositive ? 'text-green-600' : 'text-red-600'
          }`}>
            <TrendingUp className={`h-3 w-3 mr-1 ${
              trend.isPositive ? '' : 'rotate-180'
            }`} />
            {trend.value}% {trend.label}
          </div>
        )}
      </CardContent>
    </Card>
  );
}

export function StockCards() {
  // These would come from your API in a real app
  const stockData = [
    {
      title: 'Total Raw Materials',
      value: 1247,
      subtitle: 'Items in stock',
      icon: Package,
      trend: { value: 12, label: 'from last month', isPositive: true }
    },
    {
      title: 'Finished Goods',
      value: 892,
      subtitle: 'Ready for shipment',
      icon: Boxes,
      trend: { value: 8, label: 'from last month', isPositive: true }
    },
    {
      title: 'Low Stock Items',
      value: 23,
      subtitle: 'Need reordering',
      icon: AlertTriangle,
      trend: { value: 5, label: 'from last week', isPositive: false }
    },
    {
      title: 'Total Value',
      value: '$125,430',
      subtitle: 'Current inventory value',
      icon: TrendingUp,
      trend: { value: 15, label: 'from last month', isPositive: true }
    }
  ];

  return (
    <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
      {stockData.map((item, index) => (
        <StockCard key={index} {...item} />
      ))}
    </div>
  );
}
```

**Create `project/src/components/dashboard/InventoryOverview.tsx`:**
```typescript
'use client';

import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card';
import { Badge } from '@/components/ui/badge';

interface InventoryItem {
  id: number;
  name: string;
  category: 'raw_material' | 'finished_good';
  currentStock: number;
  unit: string;
  status: 'good' | 'low' | 'critical';
  area: string;
}

function getStatusColor(status: string) {
  switch (status) {
    case 'good': return 'bg-green-100 text-green-800';
    case 'low': return 'bg-yellow-100 text-yellow-800';
    case 'critical': return 'bg-red-100 text-red-800';
    default: return 'bg-gray-100 text-gray-800';
  }
}

export function InventoryOverview() {
  // Mock data - replace with real API call
  const inventoryItems: InventoryItem[] = [
    {
      id: 1,
      name: 'Steel Rods',
      category: 'raw_material',
      currentStock: 150,
      unit: 'kg',
      status: 'good',
      area: 'North Region'
    },
    {
      id: 2,
      name: 'Motor Assembly',
      category: 'finished_good',
      currentStock: 25,
      unit: 'pieces',
      status: 'low',
      area: 'North Region'
    },
    {
      id: 3,
      name: 'Copper Wire',
      category: 'raw_material',
      currentStock: 5,
      unit: 'meters',
      status: 'critical',
      area: 'South Region'
    },
    {
      id: 4,
      name: 'Control Panel',
      category: 'finished_good',
      currentStock: 40,
      unit: 'pieces',
      status: 'good',
      area: 'East Region'
    }
  ];

  return (
    <Card>
      <CardHeader>
        <CardTitle>Inventory Overview</CardTitle>
      </CardHeader>
      <CardContent>
        <div className="space-y-4">
          {inventoryItems.map((item) => (
            <div key={item.id} className="flex items-center justify-between p-3 border rounded-lg">
              <div className="flex-1">
                <h4 className="font-medium">{item.name}</h4>
                <p className="text-sm text-gray-600">
                  {item.category === 'raw_material' ? 'Raw Material' : 'Finished Good'} • {item.area}
                </p>
              </div>
              <div className="text-right">
                <p className="font-medium">{item.currentStock} {item.unit}</p>
                <Badge className={getStatusColor(item.status)}>
                  {item.status}
                </Badge>
              </div>
            </div>
          ))}
        </div>
      </CardContent>
    </Card>
  );
}
```

**Create `project/src/components/dashboard/RecentActivity.tsx`:**
```typescript
'use client';

import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card';
import { Avatar, AvatarFallback } from '@/components/ui/avatar';

interface ActivityItem {
  id: number;
  user: string;
  action: string;
  item: string;
  timestamp: string;
  type: 'update' | 'alert' | 'reorder';
}

function getActivityIcon(type: string) {
  switch (type) {
    case 'update': return '📝';
    case 'alert': return '⚠️';
    case 'reorder': return '🔄';
    default: return '📋';
  }
}

export function RecentActivity() {
  // Mock data - replace with real API call
  const activities: ActivityItem[] = [
    {
      id: 1,
      user: 'John Doe',
      action: 'Updated stock level',
      item: 'Steel Rods',
      timestamp: '2 hours ago',
      type: 'update'
    },
    {
      id: 2,
      user: 'System',
      action: 'Low stock alert',
      item: 'Copper Wire',
      timestamp: '4 hours ago',
      type: 'alert'
    },
    {
      id: 3,
      user: 'Jane Smith',
      action: 'Reorder requested',
      item: 'Motor Assembly',
      timestamp: '1 day ago',
      type: 'reorder'
    },
    {
      id: 4,
      user: 'Mike Johnson',
      action: 'Added new item',
      item: 'Control Panel',
      timestamp: '2 days ago',
      type: 'update'
    }
  ];

  return (
    <Card>
      <CardHeader>
        <CardTitle>Recent Activity</CardTitle>
      </CardHeader>
      <CardContent>
        <div className="space-y-4">
          {activities.map((activity) => (
            <div key={activity.id} className="flex items-start space-x-3">
              <div className="text-lg">{getActivityIcon(activity.type)}</div>
              <div className="flex-1 space-y-1">
                <p className="text-sm">
                  <span className="font-medium">{activity.user}</span>{' '}
                  {activity.action}
                </p>
                <p className="text-sm font-medium text-blue-600">{activity.item}</p>
                <p className="text-xs text-gray-500">{activity.timestamp}</p>
              </div>
            </div>
          ))}
        </div>
      </CardContent>
    </Card>
  );
}
```

**Update `project/src/app/page.tsx` to redirect to dashboard:**
```typescript
'use client';

import { useUser, SignInButton, SignUpButton } from "@clerk/nextjs";
import { useRouter } from 'next/navigation';
import { useEffect } from 'react';

export default function Home() {
  const { isLoaded, isSignedIn, user } = useUser();
  const router = useRouter();

  useEffect(() => {
    // Only redirect after Clerk is loaded and user is confirmed signed in
    if (isLoaded && isSignedIn) {
      router.push('/dashboard');
    }
  }, [isLoaded, isSignedIn, router]);

  // Show loading while Clerk is initializing
  if (!isLoaded) {
    return (
      <main className="min-h-screen flex items-center justify-center bg-gray-50">
        <div className="text-center">
          <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600 mx-auto mb-4"></div>
          <p className="text-gray-600">Loading...</p>
        </div>
      </main>
    );
  }

  // If user is signed in, show loading while redirecting
  if (isSignedIn) {
    return (
      <main className="min-h-screen flex items-center justify-center bg-gray-50">
        <div className="text-center">
          <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600 mx-auto mb-4"></div>
          <p className="text-gray-600">Redirecting to dashboard...</p>
        </div>
      </main>
    );
  }

  return (
    <main className="min-h-screen flex flex-col items-center justify-center bg-gray-50 px-4">
      <div className="max-w-md w-full space-y-8">
        <div className="text-center">
          <h1 className="text-4xl font-bold text-gray-900 mb-2">
            Inventory Dashboard
          </h1>
          <p className="text-gray-600 mb-8">
            Monitor stock quantities for raw materials and finished goods
          </p>
        </div>
        
        <div className="space-y-4">
          <SignInButton 
            mode="modal"
            forceRedirectUrl="/dashboard"
            fallbackRedirectUrl="/dashboard"
          >
            <button className="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-4 rounded-lg transition-colors">
              Sign In
            </button>
          </SignInButton>
          
          <SignUpButton 
            mode="modal"
            forceRedirectUrl="/dashboard"
            fallbackRedirectUrl="/dashboard"
          >
            <button className="w-full bg-green-600 hover:bg-green-700 text-white font-bold py-3 px-4 rounded-lg transition-colors">
              Sign Up
            </button>
          </SignUpButton>
        </div>
        
        <div className="text-center text-sm text-gray-500">
          <p>Secure authentication powered by Clerk</p>
        </div>
      </div>
    </main>
  );
}
```

**Also update `project/src/components/UserSyncWrapper.tsx` to handle redirect properly:**
```typescript
'use client';

import { useUser } from '@clerk/nextjs';
import { useEffect, useState } from 'react';
import { useRouter } from 'next/navigation';

export function UserSyncWrapper({ children }: { children: React.ReactNode }) {
  const { isLoaded, isSignedIn, user } = useUser();
  const [syncAttempted, setSyncAttempted] = useState(false);
  const [syncStatus, setSyncStatus] = useState<'idle' | 'syncing' | 'success' | 'error'>('idle');
  const router = useRouter();

  useEffect(() => {
    const syncUser = async () => {
      if (isLoaded && isSignedIn && user && !syncAttempted) {
        setSyncAttempted(true);
        setSyncStatus('syncing');
        
        console.log('Attempting to sync user:', user.id, user.emailAddresses[0]?.emailAddress);
        
        try {
          const response = await fetch('/api/auth/sync-user', {
            method: 'POST',
            headers: {
              'Content-Type': 'application/json',
            },
          });
          
          const result = await response.json();
          console.log('Sync response:', result);
          
          if (response.ok) {
            console.log('User synced successfully');
            setSyncStatus('success');
            
            // If user just signed in/up and we're on home page, redirect to dashboard
            if (window.location.pathname === '/') {
              router.push('/dashboard');
            }
          } else {
            console.error('Failed to sync user:', result);
            setSyncStatus('error');
          }
        } catch (error) {
          console.error('Error syncing user:', error);
          setSyncStatus('error');
        }
      }
    };

    syncUser();
  }, [isLoaded, isSignedIn, user, syncAttempted, router]);

  // Debug info - remove in production
  if (isLoaded && isSignedIn && syncStatus !== 'idle') {
    console.log('Sync status:', syncStatus, 'User ID:', user?.id);
  }

  return <>{children}</>;
}
```

### Step 12: Fix Authentication State Issues

**Create `project/src/components/auth/AuthGuard.tsx` (Alternative approach):**
```typescript
'use client';

import { useUser } from '@clerk/nextjs';
import { useRouter } from 'next/navigation';
import { useEffect } from 'react';

interface AuthGuardProps {
  children: React.ReactNode;
  requireAuth?: boolean;
  redirectTo?: string;
}

export function AuthGuard({ 
  children, 
  requireAuth = true, 
  redirectTo = '/' 
}: AuthGuardProps) {
  const { isLoaded, isSignedIn } = useUser();
  const router = useRouter();

  useEffect(() => {
    if (isLoaded) {
      if (requireAuth && !isSignedIn) {
        router.push(redirectTo);
      } else if (!requireAuth && isSignedIn && redirectTo === '/dashboard') {
        router.push('/dashboard');
      }
    }
  }, [isLoaded, isSignedIn, requireAuth, redirectTo, router]);

  // Show loading while checking authentication
  if (!isLoaded) {
    return (
      <div className="min-h-screen flex items-center justify-center bg-gray-50">
        <div className="text-center">
          <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600 mx-auto mb-4"></div>
          <p className="text-gray-600">Loading...</p>
        </div>
      </div>
    );
  }

  // Show loading while redirecting
  if (requireAuth && !isSignedIn) {
    return (
      <div className="min-h-screen flex items-center justify-center bg-gray-50">
        <div className="text-center">
          <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600 mx-auto mb-4"></div>
          <p className="text-gray-600">Redirecting to login...</p>
        </div>
      </div>
    );
  }

  if (!requireAuth && isSignedIn) {
    return (
      <div className="min-h-screen flex items-center justify-center bg-gray-50">
        <div className="text-center">
          <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600 mx-auto mb-4"></div>
          <p className="text-gray-600">Redirecting to dashboard...</p>
        </div>
      </div>
    );
  }

  return <>{children}</>;
}
```

### Middleware Configuration
```typescript
// middleware.ts
import { clerkMiddleware, createRouteMatcher } from '@clerk/nextjs/server';

const isPublicRoute = createRouteMatcher(['/sign-in(.*)', '/sign-up(.*)']);

export default clerkMiddleware((auth, request) => {
  if (!isPublicRoute(request)) {
    auth().protect();
  }
});

export const config = {
  matcher: [
    '/((?!_next|[^?]*\\.(?:html?|css|js(?!on)|jpe?g|webp|png|gif|svg|ttf|woff2?|ico|csv|docx?|xlsx?|zip|webmanifest)).*)',
    '/(api|trpc)(.*)',
  ],
};
```

### Project Structure Setup
```
dashboard_03/
├── .env.local
├── middleware.ts
├── next.config.js
├── tailwind.config.js
├── components.json (shadcn/ui config)
├── app/
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── lib/
│   ├── supabase.ts
│   ├── utils.ts
│   └── validations.ts
└── types/
    └── database.ts
```

