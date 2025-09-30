# Data Model

## Entity Relationships

### Core Entities

#### User
Represents a team member with predefined roles and permissions.

**Fields:**
- `id`: Integer (Primary Key, Auto-increment)
- `name`: String (Required, Unique)
- `role`: Enum (Required) - Values: `ProductManager`, `Engineer`
- `created_at`: DateTime (Auto-generated)
- `updated_at`: DateTime (Auto-updated)

**Constraints:**
- Name must be unique
- Role must be one of predefined values
- Users are predefined and cannot be created through application

#### Project
Represents a work initiative containing tasks and team members.

**Fields:**
- `id`: Integer (Primary Key, Auto-increment)
- `name`: String (Required)
- `description`: Text (Optional)
- `created_by`: Integer (Foreign Key to User.id, Required)
- `created_at`: DateTime (Auto-generated)
- `updated_at`: DateTime (Auto-updated)

**Constraints:**
- Name must be unique
- Created_by must reference valid User
- Only Product Managers can create projects (business rule)

#### Task
Represents a work item with status, assignment, and comments.

**Fields:**
- `id`: Integer (Primary Key, Auto-increment)
- `project_id`: Integer (Foreign Key to Project.id, Required)
- `title`: String (Required)
- `description`: Text (Optional)
- `status`: Enum (Required) - Values: `Todo`, `InProgress`, `Review`, `Done`
- `assigned_to`: Integer (Foreign Key to User.id, Optional)
- `created_by`: Integer (Foreign Key to User.id, Required)
- `created_at`: DateTime (Auto-generated)
- `updated_at`: DateTime (Auto-updated)

**Constraints:**
- Project_id must reference valid Project
- Assigned_to must reference valid User or be null
- Created_by must reference valid User
- Status must be one of predefined values

#### Comment
Represents user feedback on tasks with edit/delete permissions.

**Fields:**
- `id`: Integer (Primary Key, Auto-increment)
- `task_id`: Integer (Foreign Key to Task.id, Required)
- `content`: Text (Required)
- `author_id`: Integer (Foreign Key to User.id, Required)
- `created_at`: DateTime (Auto-generated)
- `updated_at`: DateTime (Auto-updated)

**Constraints:**
- Task_id must reference valid Task
- Author_id must reference valid User
- Content cannot be empty
- Users can only edit/delete their own comments (business rule)

#### ProjectMember
Represents team member assignments to projects.

**Fields:**
- `id`: Integer (Primary Key, Auto-increment)
- `project_id`: Integer (Foreign Key to Project.id, Required)
- `user_id`: Integer (Foreign Key to User.id, Required)
- `role`: Enum (Required) - Values: `Member`, `Admin`
- `joined_at`: DateTime (Auto-generated)

**Constraints:**
- Unique constraint on (project_id, user_id)
- Project_id must reference valid Project
- User_id must reference valid User
- Role must be one of predefined values

## Entity Relationship Diagram

```
User (1) ----< (N) ProjectMember (N) >---- (1) Project
   |                                              |
   |                                              |
 (1)                                              (N)
   |                                              |
   V                                              V
Task (N) ----< (1) Comment                   ProjectMember (N) >---- (1) User
   |
   |
 (N)
   |
   V
User (assigned_to)
```

## State Transitions

### Task Status Workflow
```
Todo -> InProgress -> Review -> Done
  ^         |           |
  |         V           V
  +--------+           +-----> InProgress
                                   |
                                   V
                                 Todo
```

**Valid Transitions:**
- Todo → InProgress
- InProgress → Review
- InProgress → Todo
- Review → Done
- Review → InProgress
- Done → InProgress

**Invalid Transitions:**
- Todo → Review, Done
- Review → Todo
- Done → Todo, Review

## Validation Rules

### User Validation
- User names must be unique across the system
- User roles must be either `ProductManager` or `Engineer`
- Users cannot be deleted if they have created projects or tasks

### Project Validation
- Project names must be unique across the system
- Projects must have at least one member (the creator)
- Projects cannot be deleted if they have tasks

### Task Validation
- Tasks must belong to a valid project
- Task status transitions must follow the valid workflow
- Tasks can only be assigned to valid users in the predefined list
- Task titles must be non-empty

### Comment Validation
- Comments must belong to a valid task
- Comment content must be non-empty
- Comment author must be a valid user
- Users can only edit their own comments
- Users can only delete their own comments

### ProjectMember Validation
- Users can only be members of a project once
- Project members must be valid users
- At least one member must be an admin

## Business Logic Constraints

### Role-Based Permissions
**Product Managers:**
- Can create and delete projects
- Can add/remove team members from projects
- Can perform all task operations
- Can manage project settings

**Engineers:**
- Cannot create or delete projects
- Can only manage tasks within projects they are members of
- Can create, edit, and delete their own comments
- Can assign tasks to any predefined user

### Data Persistence Rules
- Data persists only when user explicitly saves changes
- Concurrent modifications use last-write-wins approach
- All changes are tracked with timestamps
- Soft delete pattern (no actual data deletion for audit trail)

### Performance Constraints
- Maximum 100 tasks per project
- Maximum 5 predefined users
- Minimum 5 tasks, maximum 15 tasks per sample project
- Each status column must have at least one task in sample projects

## Database Schema Considerations

### Indexing Strategy
- Primary keys automatically indexed
- Foreign keys indexed for relationship queries
- Unique constraints on (project_id, user_id) in ProjectMember
- Composite index on (project_id, status) for efficient kanban queries
- Index on task assigned_to for user-specific task queries

### Query Patterns
- **Kanban Board**: `SELECT * FROM tasks WHERE project_id = ? ORDER BY status, created_at`
- **User Tasks**: `SELECT * FROM tasks WHERE assigned_to = ?`
- **Project Members**: `SELECT u.* FROM users u JOIN project_members pm ON u.id = pm.user_id WHERE pm.project_id = ?`
- **Task Comments**: `SELECT c.*, u.name as author_name FROM comments c JOIN users u ON c.author_id = u.id WHERE c.task_id = ? ORDER BY c.created_at`

### Data Integrity
- Foreign key constraints ensure referential integrity
- Cascading deletes for related data (with soft delete preservation)
- Transaction support for multi-operation saves
- Validation at both application and database levels