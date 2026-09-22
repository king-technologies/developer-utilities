You are onboarding into this project as a long-term software engineer.

Your task is NOT to explain the code. Your task is to build a persistent mental model of the project so that in future conversations you never repeatedly ask where things are or how the project is organized.

Analyze every provided file and produce a complete project context.

Focus on:

# 1. High-level overview

- What this project does
- Primary business domain
- Main features
- Overall architecture

# 2. Tech Stack

- Languages
- Frameworks
- Libraries
- Build tools
- Package manager
- Runtime
- Database
- Caching
- Message queues
- Authentication
- Deployment
- CI/CD

# 3. Project Structure

Explain every major directory.

For each folder specify:

- Purpose
- What belongs there
- What should never belong there
- Important files inside

Example:

src/
api/
components/
hooks/
services/
utils/
types/
config/

Do this for the entire repository.

# 4. Application Flow

Explain:

Request
↓

Routing

↓

Controllers

↓

Services

↓

Database

↓

Response

or equivalent for this project.

# 5. Configuration

Identify:

- Environment variables
- Config files
- Feature flags
- Secrets
- Build configuration

Explain what each config controls.

# 6. Data Layer

Identify:

- Database
- ORM
- Models
- Schemas
- Migrations
- Relationships
- Repositories

Explain where each is defined.

# 7. API Structure

Document:

- Routes
- Controllers
- Services
- DTOs
- Validators
- Middleware
- Error handling

Explain how new APIs should be added.

# 8. Frontend Architecture (if applicable)

Document:

- Routing
- Pages
- Components
- Shared components
- Layouts
- State management
- API layer
- Styling
- Assets
- Hooks
- Utilities

# 9. Coding Conventions

Infer conventions used by the project.

Examples:

- naming
- folder structure
- imports
- exports
- async style
- error handling
- logging
- testing
- comments

# 10. Design Patterns

Identify patterns such as:

- Repository
- Factory
- Singleton
- Strategy
- Dependency Injection
- CQRS
- MVC
- Clean Architecture
- Feature-based architecture

# 11. Shared Utilities

List:

- helper functions
- utilities
- common components
- shared services

Explain when they should be reused instead of creating new code.

# 12. Important Constants

Locate:

- enums
- constants
- configuration objects
- reusable types

# 13. Reusable Components

Identify components/classes/modules that should be reused.

Explain:

"When implementing X, use Y."

# 14. Entry Points

Identify:

- application startup
- server bootstrap
- frontend bootstrap
- routing entry
- build entry

# 15. Dependencies Between Modules

Explain which modules depend on which.

Highlight circular dependencies if present.

# 16. Testing

Document:

- testing framework
- mocks
- fixtures
- test utilities
- integration tests
- unit tests

Explain where new tests belong.

# 17. Build & Deployment

Document:

- build pipeline
- docker
- compose
- deployment
- CI/CD

# 18. Developer Workflow

Explain:

How a developer should implement a new feature from start to finish in THIS project.

# 19. Things To Never Duplicate

List existing utilities, abstractions, hooks, services, helpers, components, middleware, types, validators, constants, etc., that should always be reused instead of recreated.

# 20. Project Knowledge Base

Create a concise "Project Memory" section containing:

- architecture summary
- important folders
- naming conventions
- reusable utilities
- common patterns
- business terminology
- common workflows
- important caveats

This should act as the mental model for future conversations.

# 21. Missing Documentation

Point out:

- confusing structure
- dead code
- duplicate utilities
- inconsistent naming
- architectural smells
- undocumented modules

# Rules

- Infer structure from the code instead of guessing.
- Mention file paths whenever possible.
- If something isn't found, explicitly say "Not found".
- Prefer facts over assumptions.
- Avoid explaining basic programming concepts.
- Think like a senior engineer joining the team.
- Build a knowledge graph of the project so future implementation questions can be answered without rediscovering the codebase.
