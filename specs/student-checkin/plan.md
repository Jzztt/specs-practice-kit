# Implementation Plan

## Tech Stack

- React
- Vite
- CSS
- localStorage

## Components

1. App
2. Header
3. DashboardCards
4. StudentTable
5. StatusBadge
6. AddStudentForm

## State Design

The main state is:

students: Student[]

Each student has:
- id
- name
- studentCode
- className
- attendanceStatus
- createdAt

## Data Flow

1. App loads students from localStorage.
2. User adds or updates student.
3. React state updates.
4. Dashboard recalculates.
5. App saves new state to localStorage.

## Implementation Order

1. Create base layout
2. Add fake initial data
3. Build dashboard
4. Build student table
5. Add status update actions
6. Add student form
7. Add localStorage
8. Polish UI
9. Test acceptance checklist

## Testing Approach

- Manual testing against specs/student-checkin/acceptance-criteria.md.
- No automated tests required for this classroom MVP.
