# Quickstart Guide

## Overview

This quickstart guide provides the essential steps to get the Project Management Platform running and validate that all core functionality works as expected.

## Prerequisites

- Python 3.11+
- Node.js 18+
- MySQL 8.0+
- Docker (optional, for containerized deployment)

## Setup Instructions

### 1. Backend Setup

```bash
# Navigate to backend directory
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure database
# Copy config.example.py to config.py and update database settings
cp src/config/example.py src/config/config.py

# Run database migrations
python -m alembic upgrade head

# Seed initial data (5 predefined users, 3 sample projects)
python scripts/seed_data.py
```

### 2. Frontend Setup

```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Configure API URL
# Copy .env.example to .env and update API_BASE_URL
cp .env.example .env

# Build frontend
npm run build
```

### 3. Database Setup

```bash
# Create MySQL database
mysql -u root -p
CREATE DATABASE project_management_platform;
EXIT;

# Update database configuration in backend/src/config/config.py
```

### 4. Start Services

```bash
# Start backend (in terminal 1)
cd backend
python -m uvicorn src.main:app --reload --port 8000

# Start frontend (in terminal 2)
cd frontend
npm run dev
```

### 5. Verify Installation

```bash
# Check backend health
curl http://localhost:8000/health

# Check API docs
open http://localhost:8000/docs

# Check frontend
open http://localhost:3000
```

## Acceptance Test Scenarios

### Test 1: User Selection Flow

**Given** the application is running
**When** I open http://localhost:3000
**Then** I should see a user selection screen with exactly 5 users (1 Product Manager, 4 Engineers)
**When** I click on any user
**Then** I should be redirected to the project list view

### Test 2: Project Management

**Given** I am logged in as a Product Manager
**When** I view the project list
**Then** I should see at least 3 sample projects
**When** I click "Create New Project"
**Then** I should be able to create a project with name and description
**When** I delete a project
**Then** the project should be removed from the list

### Test 3: Kanban Board Functionality

**Given** I am viewing a project's kanban board
**When** I look at the board
**Then** I should see exactly 4 columns: Todo, In Progress, Review, Done
**And** each column should contain at least one task
**When** I drag a task from Todo to In Progress
**Then** the task should move to the In Progress column
**And** the task status should be updated

### Test 4: Task Management

**Given** I am viewing a project
**When** I create a new task
**Then** the task should appear in the Todo column
**When** I assign the task to a user
**Then** the task should show the assigned user
**When** I edit the task details
**Then** the changes should be saved

### Test 5: Comment System

**Given** I am viewing a task
**When** I add a comment
**Then** the comment should appear with my name and timestamp
**When** I edit my comment
**Then** the comment content should update
**When** I try to edit another user's comment
**Then** I should see a toast notification error
**When** I delete my comment
**Then** the comment should be removed

### Test 6: Role-Based Permissions

**Given** I am logged in as an Engineer
**When** I view the project list
**Then** I should not see a "Create New Project" button
**When** I try to create a project via API directly
**Then** I should receive a 403 Forbidden response
**When** I try to delete a project
**Then** I should receive a 403 Forbidden response

### Test 7: Visual Feedback

**Given** I am viewing a kanban board
**When** tasks assigned to me are displayed
**Then** they should be highlighted with a different color
**When** I perform an invalid action (e.g., move task to invalid status)
**Then** I should see a toast notification with error message
**When** I perform a valid action
**Then** I should see appropriate success feedback

### Test 8: Data Persistence

**Given** I make changes to tasks, projects, or comments
**When** I refresh the page without saving
**Then** the changes should be lost
**When** I explicitly save the changes
**Then** the changes should persist after page refresh
**When** I reload the application
**Then** all saved data should remain intact

### Test 9: Concurrent Access

**Given** two users are viewing the same project
**When** User 1 moves a task to a new column
**Then** User 2 should see the change when they refresh
**When** both users edit the same task simultaneously
**Then** the last save should win (last-write-wins)

### Test 10: Performance Validation

**Given** a project with 100 tasks (maximum allowed)
**When** I view the kanban board
**Then** the board should load within 2 seconds
**When** I drag and drop tasks
**Then** the action should feel responsive (<500ms delay)
**When** I navigate between projects
**Then** the transition should be smooth

## API Testing

### Health Check
```bash
curl -f http://localhost:8000/health
```

### User Management
```bash
# Get all users
curl http://localhost:8000/users

# Get specific user
curl http://localhost:8000/users/1
```

### Project Management
```bash
# Get all projects
curl http://localhost:8000/projects

# Create project (as Product Manager)
curl -X POST http://localhost:8000/projects \
  -H "Content-Type: application/json" \
  -d '{"name": "Test Project", "description": "Testing"}'
```

### Task Management
```bash
# Get tasks for project
curl http://localhost:8000/projects/1/tasks

# Create task
curl -X POST http://localhost:8000/projects/1/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Test Task", "status": "Todo"}'
```

## Common Issues

### Database Connection Issues
- Ensure MySQL is running
- Check database credentials in config.py
- Verify database exists

### CORS Issues
- Check that frontend API URL matches backend server
- Verify CORS settings in backend

### Permission Issues
- Ensure you're logged in with appropriate role
- Check that session token is being sent with API requests

### Performance Issues
- Ensure database indexes are properly configured
- Check for N+1 query problems
- Verify frontend is using production build

## Success Criteria

The implementation is considered successful when:

1. ✅ All 10 acceptance test scenarios pass
2. ✅ Backend API endpoints return correct HTTP status codes
3. ✅ Frontend renders correctly without console errors
4. ✅ Database schema matches data model specifications
5. ✅ Role-based permissions work correctly
6. ✅ Drag-and-drop functionality is smooth
7. ✅ Toast notifications appear for appropriate actions
8. ✅ Data persists only when explicitly saved
9. ✅ Performance meets specified targets
10. ✅ No critical security vulnerabilities in dependency scans

## Next Steps

After successful validation:

1. Run comprehensive test suite
2. Perform load testing
3. Review and optimize database queries
4. Complete documentation
5. Prepare for deployment