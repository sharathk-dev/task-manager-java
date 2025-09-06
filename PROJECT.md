# Task Manager Java - Enterprise Multi-Module Web Application

## Project Overview

A small-scale Java EE web application designed to mirror typical enterprise project structure. This Task Manager application demonstrates layered architecture, multi-module Maven setup, and common enterprise patterns used in large-scale Java applications.

**Purpose**: Educational project to understand enterprise Java application structure before working on larger office projects.

**Tech Stack**: Java 8, Maven, Tomcat 9, Eclipse IDE, H2 Database, Hikari CP, CDI/Weld, JSP, jOOQ (optional)

---

## High-Level Design (HLD)

### Architecture Pattern
```
┌─────────────────┐    ┌─────────────────┐
│   Web Module    │    │   Core Module   │
│   (WAR - web)   │────│   (JAR - core)  │
└─────────────────┘    └─────────────────┘
         │                       │
    ┌────────┐              ┌──────────┐
    │Tomcat 9│              │ H2 DB    │
    │        │              │ (In-Mem) │
    └────────┘              └──────────┘
```

### Layered Architecture
```
┌──────────────────────────────────────┐
│           Presentation Layer          │  ← JSP, Servlets
├──────────────────────────────────────┤
│            Service Layer             │  ← CDI Beans, Business Logic
├──────────────────────────────────────┤
│          Repository Layer            │  ← Data Access, JDBC/jOOQ
├──────────────────────────────────────┤
│            Domain Layer              │  ← POJOs, Entities
└──────────────────────────────────────┘
```

---

## Low-Level Design (LLD)

### Module Structure

#### Parent Module (task-manager-java)
```
task-manager-java/
├── pom.xml                    # Parent POM with module declarations
├── PROJECT.md                 # This documentation
├── core/                      # Core business logic module
└── web/                       # Web presentation module
```

#### Core Module (core) ✅
```
core/
├── pom.xml                          # JAR packaging, DB dependencies
├── src/
│   ├── main/
│   │   ├── java/com/sharathk/core/
│   │   │   ├── model/               # Domain objects (POJOs)
│   │   │   │   └── Task.java       # Task entity
│   │   │   ├── repository/         # Data access layer
│   │   │   │   ├── TaskRepository.java      # Interface
│   │   │   │   └── TaskRepositoryImpl.java  # JDBC implementation
│   │   │   ├── config/             # Configuration classes
│   │   │   │   └── DatabaseConfig.java     # H2 + Hikari setup
│   │   │   └── util/               # Utility classes
│   │   │       └── ConnectionUtil.java     # DB connection helper
│   │   └── resources/              # Configuration files
│   │       └── application.properties      # DB connection props
│   └── test/
│       ├── java/                   # Unit tests
│       └── resources/              # Test resources
└── target/                         # Maven build output
```

#### Web Module (web) ✅
```
web/
├── pom.xml                         # WAR packaging, web dependencies
├── src/
│   ├── main/
│   │   ├── java/com/sharathk/web/
│   │   │   ├── servlet/            # Controllers (Servlets)
│   │   │   │   ├── HelloServlet.java       # Initial test servlet
│   │   │   │   └── TaskApiServlet.java     # REST-like API endpoints
│   │   │   ├── service/            # Business services (CDI beans)
│   │   │   │   └── TaskService.java       # Task business logic
│   │   │   └── listener/           # Application lifecycle
│   │   │       └── AppStartupListener.java # DB initialization
│   │   ├── resources/              # Configuration files
│   │   └── webapp/                 # Web content
│   │       ├── WEB-INF/
│   │       │   ├── web.xml        # Servlet configuration
│   │       │   └── beans.xml      # CDI configuration
│   │       ├── index.jsp          # Task list UI
│   │       ├── css/               # Stylesheets
│   │       ├── js/                # JavaScript files
│   │       └── META-INF/
│   │           └── MANIFEST.MF
│   └── test/
│       ├── java/                   # Integration tests
│       └── resources/              # Test resources
└── target/                         # Maven build output (build/ will be removed)
```

---

## Component Details

### Core Module Components

#### 1. Task.java (Domain Model)
```java
// Simple POJO representing a task
- Long id
- String title
- String description
- boolean completed
- LocalDateTime createdAt
- LocalDateTime updatedAt
```

#### 2. TaskRepository Interface & Implementation
```java
// Data access abstraction
- findAll() : List<Task>
- findById(Long id) : Optional<Task>
- save(Task task) : Task
- update(Task task) : Task
- delete(Long id) : boolean
```

#### 3. DatabaseConfig.java
- H2 in-memory database setup
- Hikari connection pool configuration
- Schema initialization (CREATE TABLE tasks)

### Web Module Components

#### 1. HelloServlet.java
- Simple GET endpoint at `/hello`
- Returns "Hello World" response
- Validates basic servlet setup

#### 2. TaskApiServlet.java
```java
// RESTful-style API endpoints
GET    /api/tasks       - List all tasks
GET    /api/tasks/{id}  - Get specific task
POST   /api/tasks       - Create new task
PUT    /api/tasks/{id}  - Update task
DELETE /api/tasks/{id}  - Delete task
```

#### 3. TaskService.java (CDI Bean)
```java
// Business logic layer
@ApplicationScoped
- @Inject TaskRepository repository
- Business rules and validation
- Transaction management (future)
```

#### 4. index.jsp
- Simple HTML form for task creation
- JavaScript AJAX calls to /api/tasks
- Dynamic task list rendering

#### 5. AppStartupListener.java
```java
// ServletContextListener
- Database initialization on startup
- Sample data insertion
- Graceful shutdown handling
```

---

## Future Module Possibilities

### 1. Security Module (security)
```
- Authentication filters
- Authorization logic
- User management
- Session handling
```

### 2. Common/Shared Module (common)
```
- Cross-cutting concerns
- Logging utilities
- Exception handling
- Constants and enums
```

### 3. API Module (api)
```
- REST API interfaces
- DTOs for API contracts
- OpenAPI/Swagger documentation
```

### 4. Integration Module (integration)
```
- External service clients
- Message queue integration
- File processing utilities
```

---

## Development Milestones

### Milestone 1: Skeleton Project ✅
**Goal**: Basic multi-module structure with working HelloServlet

**Tasks Completed**:
- [x] Parent POM configuration
- [x] Core module JAR setup
- [x] Web module WAR setup
- [x] HelloServlet responding at `/hello`
- [x] Maven validation successful

**Verification**: `mvn clean compile` + Tomcat deployment + browser test

---

### Milestone 2: Repository Layer
**Goal**: Task POJO + H2 database + basic CRUD operations

**Tasks**:
- [ ] Add H2 and Hikari dependencies to core/pom.xml
- [ ] Create Task.java POJO with basic fields
- [ ] Create TaskRepository interface
- [ ] Implement TaskRepositoryImpl with JDBC
- [ ] Create DatabaseConfig for H2 setup
- [ ] Add TaskApiServlet with GET /api/tasks endpoint
- [ ] Test CRUD operations via HTTP calls

**Dependencies**:
```xml
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <version>1.4.200</version>
</dependency>
<dependency>
    <groupId>com.zaxxer</groupId>
    <artifactId>HikariCP</artifactId>
    <version>3.4.5</version>
</dependency>
```

**Verification**: POST/GET/PUT/DELETE requests to /api/tasks work correctly

---

### Milestone 3: Service Layer
**Goal**: TaskService with business logic, servlet delegation pattern

**Tasks**:
- [ ] Create TaskService class with business methods
- [ ] Add validation rules (non-empty title, etc.)
- [ ] Update TaskApiServlet to use TaskService
- [ ] Implement proper error handling
- [ ] Add logging framework (SLF4J + Logback)

**Business Rules Examples**:
- Task title cannot be empty
- Task title max length 100 chars
- Cannot delete completed tasks (business rule)

**Verification**: Business rules enforced, proper error responses

---

### Milestone 4: CDI Integration
**Goal**: Dependency injection with CDI/Weld

**Tasks**:
- [ ] Add Weld CDI dependencies to web/pom.xml
- [ ] Create beans.xml configuration
- [ ] Add @ApplicationScoped to TaskService
- [ ] Add @Inject annotations in servlets
- [ ] Test CDI container startup

**Dependencies**:
```xml
<dependency>
    <groupId>org.jboss.weld.servlet</groupId>
    <artifactId>weld-servlet-core</artifactId>
    <version>3.1.9.Final</version>
</dependency>
```

**Verification**: No more `new TaskService()` - all via @Inject

---

### Milestone 5: JSP Frontend
**Goal**: Simple web UI for task management

**Tasks**:
- [ ] Create index.jsp with task list
- [ ] Add HTML form for new task creation
- [ ] Implement JavaScript for AJAX calls
- [ ] Add basic CSS styling
- [ ] Handle success/error messages

**Features**:
- Display all tasks in a table
- Add new task form
- Mark task as complete checkbox
- Delete task button

**Verification**: Full web UI works without direct API calls

---

### Milestone 6: jOOQ Integration (Optional)
**Goal**: Replace raw JDBC with type-safe jOOQ

**Tasks**:
- [ ] Add jOOQ dependencies and Maven plugin
- [ ] Generate jOOQ classes from H2 schema
- [ ] Refactor TaskRepositoryImpl to use jOOQ
- [ ] Compare performance and maintainability

**Benefits**:
- Type-safe SQL queries
- Better IDE support
- Reduced SQL errors

**Verification**: All existing functionality works with jOOQ implementation

---

## Development Guidelines

### Code Standards
- Java 8 features where appropriate
- Proper exception handling
- Comprehensive logging
- Unit tests for business logic
- Integration tests for repositories

### Maven Best Practices
- Version management in parent POM
- Dependency management section
- Consistent plugin versions
- Profile-based configuration

### Eclipse Setup
- Import as Maven projects
- Configure Tomcat 9 server
- Set up debugging configuration
- Use Eclipse Web Tools Platform (WTP)

### Git Workflow
- Feature branches for each milestone
- Commit at logical checkpoints
- Tag releases at milestone completion
- Push to GitHub after each milestone

---

## Running the Application

### Prerequisites
- JDK 8
- Eclipse IDE with Maven and WTP
- Tomcat 9
- Git

### Setup Steps
1. Clone repository
2. Import Maven projects into Eclipse
3. Configure Tomcat server in Eclipse
4. Run `mvn clean compile` to verify build
5. Deploy to Tomcat via "Run on Server"
6. Access application at `http://localhost:8080/web/`

### Testing Endpoints
```bash
# Hello endpoint
curl http://localhost:8080/web/hello

# Task API endpoints (after Milestone 2)
curl -X GET http://localhost:8080/web/api/tasks
curl -X POST http://localhost:8080/web/api/tasks \
     -H "Content-Type: application/json" \
     -d '{"title":"Learn jOOQ","description":"Study jOOQ documentation"}'
```

---

This project structure provides a solid foundation for understanding enterprise Java applications while remaining simple enough for educational purposes.