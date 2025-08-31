# Fork Data Structure Planning

## Overview

This document outlines the data structure for the Fork meal planning app. The app centers around three main entities: Users (grouped into Families), Meal Suggestions, and Scheduled Meals.

## Core Entities

### 1. Users & Families

#### Family
```typescript
interface Family {
  id: string;
  name: string;
  createdAt: Date;
  updatedAt: Date;
  inviteCode?: string; // For joining families
}
```

#### User
```typescript
interface User {
  id: string;
  email: string;
  name: string;
  familyId: string;
  role: 'chef' | 'member'; // Chef can plan meals, members can suggest
  avatarUrl?: string;
  createdAt: Date;
  updatedAt: Date;
}
```

### 2. Meal Suggestions

#### MealSuggestion
```typescript
interface MealSuggestion {
  id: string;
  familyId: string;
  suggestedBy: string; // userId
  name: string;
  description?: string;
  tags?: string[]; // e.g., ['vegetarian', 'quick', 'kid-friendly']
  prepTime?: number; // in minutes
  servings?: number;
  ingredients?: string[]; // Simple list for MVP
  instructions?: string; // Simple text for MVP
  imageUrl?: string;
  isActive: boolean; // Can be archived/hidden
  createdAt: Date;
  updatedAt: Date;
}
```

### 3. Scheduled Meals

#### ScheduledMeal
```typescript
interface ScheduledMeal {
  id: string;
  familyId: string;
  mealSuggestionId: string; // Links to MealSuggestion
  scheduledDate: Date; // The date this meal is planned for
  mealType: 'breakfast' | 'lunch' | 'dinner' | 'snack'; // Default to 'dinner'
  plannedBy: string; // userId of the chef who scheduled it
  status: 'planned' | 'completed' | 'skipped';
  notes?: string; // Chef can add notes when planning
  createdAt: Date;
  updatedAt: Date;
}
```

## Relationships

1. **User → Family**: Many-to-One
   - Multiple users belong to one family
   - Users can only be in one family at a time

2. **MealSuggestion → Family**: Many-to-One
   - Suggestions are scoped to a family
   - All family members can see all suggestions

3. **MealSuggestion → User**: Many-to-One
   - Track who suggested each meal
   - Useful for showing "Your suggestions" view

4. **ScheduledMeal → MealSuggestion**: Many-to-One
   - A suggestion can be scheduled multiple times
   - Enables meal rotation and favorites tracking

5. **ScheduledMeal → Family**: Many-to-One
   - Meals are scheduled within a family context
   - Ensures data isolation between families

## Database Schema (Supabase)

### Tables

#### families
- id (uuid, primary key)
- name (text, not null)
- created_at (timestamp)
- updated_at (timestamp)
- invite_code (text, unique, nullable)

#### users
- id (uuid, primary key)
- email (text, unique, not null)
- name (text, not null)
- family_id (uuid, foreign key → families.id)
- role (text, check in ('chef', 'member'))
- avatar_url (text, nullable)
- created_at (timestamp)
- updated_at (timestamp)

#### meal_suggestions
- id (uuid, primary key)
- family_id (uuid, foreign key → families.id)
- suggested_by (uuid, foreign key → users.id)
- name (text, not null)
- description (text, nullable)
- tags (text[], nullable)
- prep_time (integer, nullable)
- servings (integer, nullable)
- ingredients (text[], nullable)
- instructions (text, nullable)
- image_url (text, nullable)
- is_active (boolean, default true)
- created_at (timestamp)
- updated_at (timestamp)

#### scheduled_meals
- id (uuid, primary key)
- family_id (uuid, foreign key → families.id)
- meal_suggestion_id (uuid, foreign key → meal_suggestions.id)
- scheduled_date (date, not null)
- meal_type (text, default 'dinner')
- planned_by (uuid, foreign key → users.id)
- status (text, default 'planned')
- notes (text, nullable)
- created_at (timestamp)
- updated_at (timestamp)

### Indexes
- scheduled_meals: (family_id, scheduled_date) - For calendar queries
- meal_suggestions: (family_id, is_active) - For active suggestions list
- users: (family_id) - For family member lists

## API Endpoints (Future)

### Authentication
- POST /auth/signup
- POST /auth/login
- POST /auth/logout

### Families
- GET /families/:id
- PUT /families/:id
- POST /families/join (with invite code)

### Users
- GET /users/me
- PUT /users/me
- GET /families/:id/members

### Meal Suggestions
- GET /families/:id/suggestions
- POST /families/:id/suggestions
- PUT /suggestions/:id
- DELETE /suggestions/:id (soft delete)

### Scheduled Meals
- GET /families/:id/meals?start_date=&end_date=
- POST /families/:id/meals
- PUT /meals/:id
- DELETE /meals/:id

## State Management (Frontend)

### Context Structure
```typescript
interface AppState {
  auth: {
    user: User | null;
    isLoading: boolean;
  };
  family: {
    current: Family | null;
    members: User[];
  };
  suggestions: {
    items: MealSuggestion[];
    isLoading: boolean;
  };
  calendar: {
    meals: ScheduledMeal[];
    currentWeek: Date;
    isLoading: boolean;
  };
}
```
